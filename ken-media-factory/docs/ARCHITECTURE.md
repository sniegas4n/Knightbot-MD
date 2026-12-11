# KEN MEDIA FACTORY — Architecture (Phase 1)

> Statut : **proposition validable** · Date : 2026-12-11 · Auteur : architecte principal (Claude Code)
> Ce document décrit ce qui **sera** construit. Rien de ce qui est décrit ici n'est encore implémenté ni testé.

---

## 0. Audit de l'environnement

### 0.1 Ce qui a été vérifié (commandes exécutées le 2026-12-11)

| Élément | Résultat | Conséquence |
|---|---|---|
| Dépôt Git courant | `Knightbot-MD` : un bot WhatsApp Node.js (Baileys), **sans rapport** avec KEN MEDIA FACTORY | Le projet est isolé dans `ken-media-factory/`. **Recommandation : créer un dépôt dédié** avant la Phase 2 (voir §12). |
| Node.js / npm | v22.23 / 10.9 | Compatible Next.js 16 et Remotion 4 |
| Python | 3.13.18 | Compatible FastAPI 0.167, Pydantic 2.14, Celery 5.7 |
| FFmpeg | 6.1.1 | Suffisant (filtres `blackdetect`, `silencedetect`, `ebur128`, `loudnorm`) |
| PostgreSQL | 16.15 (local) | Tests d'intégration locaux possibles |
| Redis | 7.0.15 (local) | File Celery testable en local |
| Docker | 29.9 | Images de déploiement constructibles |
| Chromium + Playwright | pré-installés | Nécessaire au rendu Remotion et aux tests E2E |
| Supabase CLI | **absent** | À installer en Phase 2 (`npx supabase`) |
| Machine | 4 vCPU, 15 Go RAM | Suffisant pour développer ; **pas** une machine de production |

Ce conteneur est un **environnement de développement éphémère**. Il ne doit jamais héberger la production.

### 0.2 Versions courantes des dépendances clés (registres npm / PyPI, 2026-12-11)

| Paquet | Version | Paquet | Version |
|---|---|---|---|
| next | 16.5.1 | fastapi | 0.167.0 |
| react | 19.3.1 | pydantic | 2.14.4 |
| tailwindcss | 4.3.5 | celery | 5.7.0 |
| @tanstack/react-query | 5.108.7 | anthropic (Python SDK) | 2.20.0 |
| @supabase/supabase-js | 2.120.0 | elevenlabs (Python SDK) | 2.82.0 |
| remotion / @remotion/renderer | 4.0.549 | @serwist/next (PWA) | 9.6.0 |

Les versions seront figées (lockfiles) à l'initialisation de la Phase 2.

### 0.3 Contraintes identifiées

1. **iPad = poste de commande.** Aucune exécution lourde côté client. Tout tourne dans le cloud ; l'iPad affiche, valide, prévisualise, télécharge.
2. **Rendu vidéo = CPU + Chromium.** Remotion nécessite Node + Chromium headless. Impossible dans une fonction serverless classique (Vercel) → worker de rendu dédié.
3. **Deux runtimes back-end** : Python (agents, orchestration, API) et Node (Remotion). L'architecture doit les faire coopérer sans dupliquer la logique métier.
4. **Quotas YouTube** : quota par défaut de l'API Data v3 = 10 000 unités/jour ; un upload (`videos.insert`) coûte ~1 600 unités → **~6 uploads/jour par projet Google Cloud** sans demande d'augmentation.
5. **Audit Google** : les vidéos uploadées par un projet d'API **non audité** sont verrouillées en **privé**. La publication publique automatique exige de passer l'audit de conformité YouTube API Services. C'est un prérequis administratif, pas technique.
6. **Licence Remotion** : gratuite pour les particuliers et les entreprises de ≤ 3 personnes ; une **licence entreprise** est requise au-delà. À valider selon la structure juridique de l'utilisateur.
7. **Politiques YouTube** : la politique de monétisation sur le « contenu inauthentique » (contenu produit en masse / répétitif) et l'obligation de **divulguer le contenu synthétique réaliste** s'appliquent directement à une usine de contenu IA. Le système doit les intégrer (cf. §9.4).

---

## 1. Vue d'ensemble

```
                      ┌──────────────────────────────────────────────┐
  iPad / Desktop      │  apps/web — Next.js 16 PWA (Vercel)          │
  (Safari, Chrome)───▶│  UI, Remotion <Player> (prévisualisation),    │
                      │  Supabase Auth (session), Realtime (statuts) │
                      └───────────────┬──────────────────────────────┘
                                      │ HTTPS (JWT Supabase)
                                      ▼
                      ┌──────────────────────────────────────────────┐
                      │  apps/api — FastAPI (Python)                  │
                      │  REST + WebSocket · validation Pydantic ·     │
                      │  contrôle d'accès · rate limiting · OAuth YT  │
                      └───────┬─────────────────────┬────────────────┘
                              │ enqueue             │ SQL (service role)
                              ▼                     ▼
  ┌──────────────┐   ┌──────────────────┐   ┌──────────────────────────────┐
  │ Redis        │◀─▶│ Celery workers   │──▶│ Supabase                      │
  │ (broker)     │   │ orchestrator +   │   │ PostgreSQL (source de vérité) │
  └──────────────┘   │ 10 agents        │   │ Auth · RLS · Realtime · Vault │
                     └───┬──────────────┘   └──────────────┬───────────────┘
                         │ API externes                    │ table render_jobs
                         ▼                                 ▼  (SKIP LOCKED)
     Claude API · ElevenLabs · génération    ┌──────────────────────────────┐
     d'images · YouTube Data/Analytics       │ apps/render-worker (Node)     │
                                             │ Remotion renderMedia + FFmpeg │
                                             └──────────────┬───────────────┘
                                                            ▼
                                     Stockage objet (Cloudflare R2, compatible S3)
```

**Principe directeur : PostgreSQL est la seule source de vérité de l'état du pipeline.** Redis/Celery transportent des tâches ; ils ne stockent aucun état métier. Si Redis est vidé ou un worker tué, l'orchestrateur reconstruit tout depuis la base.

---

## 2. Décisions techniques (ADR condensés)

| # | Décision | Pourquoi | Alternative écartée |
|---|---|---|---|
| D1 | **PWA Next.js 16 + React 19 + Tailwind 4 + shadcn/ui + TanStack Query** ; PWA via **Serwist** | Stack demandée, mature ; Serwist est le successeur maintenu de `next-pwa` | App native iPad (installation exigée — exclu par le cahier des charges) |
| D2 | **FastAPI + Pydantic v2** pour l'API et les agents | Écosystème IA Python, SDK Anthropic et ElevenLabs officiels, validation forte | Tout en TypeScript (possible, mais l'utilisateur a demandé Python) |
| D3 | **Orchestrateur = machine à états déterministe en code**, pas un LLM | Coûts, reprises, idempotence et validations humaines doivent être prévisibles et auditables | Un « agent superviseur » LLM qui décide de l'enchaînement (imprévisible, coûteux, difficile à reprendre) |
| D4 | **Agents = étapes de workflow appelant l'API Claude** (sorties structurées, outils whitelistés) | Chaque agent a une entrée/sortie typée et vérifiable | Claude Managed Agents (bêta, facturation au temps de session, état hors de notre base). Réévaluable pour l'agent Research. |
| D5 | **Celery 5.7 + Redis** pour les tâches Python | Demandé ; retries, timeouts, routage par file (`llm`, `media`, `publish`) | Dramatiq/ARQ (plus simples mais moins outillés) |
| D6 | **Worker de rendu Node séparé**, alimenté par une table `render_jobs` (verrou `FOR UPDATE SKIP LOCKED`) | Évite un second broker ; état durable ; reprise naturelle | BullMQ (deuxième système de files à opérer) ; Remotion Lambda (option de montée en charge, cf. §7.4) |
| D7 | **Compositions Remotion = code versionné fixe** ; les LLM produisent uniquement des **props JSON validées (Zod)** | Aucun code généré n'est jamais exécuté → exigence de sécurité satisfaite par construction | Laisser le LLM écrire des composants React (exécution de code arbitraire) |
| D8 | **Supabase** : Postgres, Auth, RLS, Realtime, Vault | Demandé ; RLS = isolation multi-chaînes au niveau base | Auth maison |
| D9 | **Temps réel via Supabase Realtime** (changements de `pipeline_stages`, `render_jobs`) + WebSocket FastAPI pour les flux de logs d'agents | Realtime respecte la RLS, aucune infra en plus | Tout via WebSocket FastAPI (il faudrait réimplémenter l'autorisation par canal) |
| D10 | **Stockage média : Cloudflare R2** (S3-compatible, **sans frais de sortie**) ; Supabase Storage pour les petits fichiers de marque | Les vidéos sont lourdes et téléchargées depuis l'iPad : l'egress coûte cher ailleurs | Supabase Storage pour tout (egress facturé au-delà du quota) |
| D11 | **Recherche web via les outils serveur de Claude** (`web_search`, `web_fetch`) avec citations | Sources traçables sans API de recherche tierce | SerpAPI/Bing (coût et intégration supplémentaires) — gardé en option |
| D12 | **Sous-titres issus des timestamps ElevenLabs** (`with-timestamps`, alignement caractère) | Synchronisation exacte, pas de transcription approximative | Whisper après coup (utilisé seulement pour le contrôle qualité) |
| D13 | **Génération d'images derrière une interface `ImageProvider`** | Aucun fournisseur n'est imposé par le cahier des charges ; prix et qualité évoluent vite | Couplage fort à un fournisseur |
| D14 | **Monorepo** : pnpm workspaces (TS) + uv (Python) | Partage des types et des templates entre l'UI (Player) et le worker de rendu | Dépôts séparés (synchronisation des schémas pénible) |

---

## 3. Structure du projet

Adaptée de la proposition du cahier des charges : les dossiers `api/agents/orchestrator/services` deviennent des modules Python d'une même application, et `video-engine` est découpé entre un **paquet de templates partagé** et un **worker**.

```
ken-media-factory/
├── apps/
│   ├── web/                      # Next.js 16 PWA
│   │   ├── app/(dashboard)/…     # 15 sections du menu
│   │   ├── components/ui/        # shadcn/ui
│   │   └── lib/                  # client API typé, Supabase client, hooks Realtime
│   ├── api/                      # FastAPI + Celery (Python, uv)
│   │   ├── kmf/api/              # routes REST, WebSocket, dépendances auth
│   │   ├── kmf/orchestrator/     # machine à états, planification, reprises
│   │   ├── kmf/agents/           # research, strategy, script, factcheck, voice,
│   │   │                         # art_director, editor, qc, publisher, analytics
│   │   ├── kmf/integrations/     # anthropic, elevenlabs, images, youtube, storage
│   │   ├── kmf/budget/           # réservations, plafonds, coûts
│   │   ├── kmf/media/            # ffprobe/ffmpeg (QC, normalisation audio)
│   │   ├── kmf/db/               # accès Postgres (SQLAlchemy 2 / asyncpg)
│   │   └── tests/
│   └── render-worker/            # Node 22 : boucle render_jobs → Remotion → R2
├── packages/
│   ├── video-templates/          # compositions Remotion + schémas Zod des props
│   └── contracts/                # types TS générés depuis l'OpenAPI FastAPI
├── supabase/
│   ├── migrations/               # SQL versionné (schéma + RLS)
│   └── seed.sql                  # données de démo, marquées is_demo = true
├── infrastructure/               # Dockerfiles, docker-compose (dev), déploiement
├── docs/                         # ARCHITECTURE.md, ROADMAP.md, adr/
├── .env.example
└── README.md
```

---

## 4. Modèle de données

Conventions : clés `uuid`, `created_at/updated_at timestamptz`, montants en **micro-dollars** (`bigint`, 1 $ = 1 000 000) pour éviter les flottants. Toute ligne porte `workspace_id` (dénormalisé) pour des politiques RLS simples et rapides.

### 4.1 Tenancy et accès

| Table | Colonnes principales |
|---|---|
| `workspaces` | id, name, owner_id, plan, settings jsonb |
| `workspace_members` | workspace_id, user_id → auth.users, role (`owner`/`admin`/`editor`/`viewer`) |
| `channel_members` | channel_id, user_id, role — restriction optionnelle par chaîne |
| `audit_log` | workspace_id, actor (user ou agent), action, entity, entity_id, diff jsonb, ip |

### 4.2 Chaînes

| Table | Colonnes principales |
|---|---|
| `channels` | workspace_id, name, slug, description, niche, audience jsonb, language, tone, editorial_guidelines text, automation_mode (`assisted`/`semi_auto`/`automated`), status (`active`/`archived`), deleted_at |
| `channel_brand` | channel_id, colors jsonb, fonts jsonb, logo_asset_id, intro/outro_asset_id, thumbnail_style jsonb |
| `voice_profiles` | channel_id, provider, voice_id, model_id, settings jsonb (stability, similarity, style, speed), pronunciation_dictionary_id, is_default |
| `video_templates` | channel_id (NULL = global), composition_id, version, props_defaults jsonb |
| `channel_policies` | channel_id, approval_gates jsonb (étapes exigeant validation), allow_auto_publish bool, default_privacy, max_videos_per_day |
| `youtube_accounts` | channel_id, youtube_channel_id, title, scopes text[], refresh_token_secret_id (→ Supabase Vault), status, last_verified_at |

### 4.3 Recherche et idéation

| Table | Colonnes principales |
|---|---|
| `research_runs` | channel_id, query, status, agent_run_id |
| `sources` | workspace_id, url, canonical_url, title, publisher, published_at, retrieved_at, content_hash, reliability (`primary`/`reputable`/`secondary`/`unknown`) |
| `findings` | research_run_id, statement, source_id, quote (extrait cité), confidence |
| `ideas` | channel_id, research_run_id, working_title, promise, angle, structure jsonb, target_duration_s, scores jsonb (intérêt, concurrence, recherche, originalité, pertinence), status (`proposed`/`accepted`/`rejected`/`produced`) |

### 4.4 Production et pipeline

| Table | Colonnes principales |
|---|---|
| `productions` | channel_id, idea_id, title, mode, status, current_stage, budget_limit_micros, spent_micros, target_duration_s, is_demo |
| `pipeline_stages` | production_id, stage (enum, §5.2), status (`pending`/`running`/`completed`/`failed`/`needs_review`/`cancelled`), attempt, requires_approval, approved_by, approved_at, input_hash, output jsonb, error jsonb, started_at, finished_at — **unique (production_id, stage)** |
| `agent_runs` | stage_id, agent, model, prompt_version, effort, idempotency_key (unique), input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, tool_calls jsonb, cost_micros, status, error, raw_response_asset_id |
| `scripts` | production_id, version, status, content jsonb (sections : hook, intro, promesse, développement, exemples, conclusion, CTA ; chaque paragraphe avec indications de narration et suggestions visuelles), word_count, est_duration_s, author (`agent`/`user`) |
| `claims` | script_id, paragraph_ref, text, kind (chiffre, date, statistique, citation, nom propre, financier), status (`verified`/`partially_verified`/`unverified`/`contradictory`), importance, source_ids uuid[], notes |
| `audio_segments` | production_id, idx, text, voice_profile_id, asset_id, alignment jsonb (timestamps caractères), duration_ms, status |
| `scenes` | production_id, idx, start_ms, end_ms, audio_segment_ids, visual_brief, component, props jsonb (validées Zod), asset_ids |
| `render_jobs` | production_id, composition_id, template_version, props_asset_id, props_hash, status, worker_id, locked_at, heartbeat_at, progress, attempt, output_asset_id, log text |
| `qc_reports` | render_job_id, verdict (`pass`/`warn`/`fail`), checks jsonb (une entrée par contrôle, avec mesures brutes), issues jsonb |
| `publications` | production_id, youtube_account_id, title, description, tags, chapters jsonb, thumbnail_asset_id, privacy, publish_at, synthetic_content_disclosure bool, made_for_kids bool, status, approved_by, youtube_video_id, upload_session_uri |
| `analytics_snapshots` | publication_id, date, metrics jsonb (vues, impressions, CTR, durée moyenne, rétention, abonnés, revenus si disponibles), source, fetched_at |

### 4.5 Ressources et coûts

| Table | Colonnes principales |
|---|---|
| `assets` | workspace_id, channel_id, production_id (nullable), kind (audio, image, video, music, sfx, font, logo, thumbnail, subtitle, render, raw_llm), storage_bucket, storage_key, mime, bytes, sha256, duration_ms, width, height, **provenance** jsonb (fournisseur, modèle, prompt), **license** (type, url, attribution, commercial_use bool) |
| `cost_events` | workspace_id, channel_id, production_id, agent_run_id, provider, category (llm, web_search, tts, image, music, sfx, render, storage), units, unit, amount_micros, estimated bool, external_ref |
| `budgets` | scope (`workspace`/`channel`/`production`), scope_id, period (`day`/`month`/`production`), limit_micros, alert_threshold_pct, hard_stop bool |
| `budget_reservations` | budget_id(s), production_id, stage_id, amount_micros, status (`held`/`settled`/`released`), expires_at |
| `notifications` | user_id, kind, payload, read_at (alimente le Web Push iOS) |

### 4.6 Sécurité des données (RLS)

- RLS **activée sur toutes les tables** exposées. Politique type : `workspace_id in (select workspace_id from workspace_members where user_id = auth.uid())`, avec restriction supplémentaire si `channel_members` est renseigné pour la chaîne.
- Rôles : `viewer` lecture ; `editor` écriture sur scripts/scènes/validations ; `admin` budgets, comptes YouTube, politiques ; `owner` suppression.
- Les workers utilisent la `service_role` **côté serveur uniquement** et appliquent eux-mêmes le contrôle d'accès des requêtes utilisateur relayées par l'API.
- Jetons OAuth YouTube et clés éventuelles par workspace : **Supabase Vault** (chiffrés), jamais dans une colonne en clair ni renvoyés au frontend.
- Suppression d'une chaîne : **archivage** (soft delete) par défaut ; suppression définitive = action `owner` explicite avec confirmation, puis purge différée des fichiers.

---

## 5. Orchestrateur et pipeline

### 5.1 Machine à états

```
idea → research → strategy → script → fact_check → voice → visuals
     → edit (scènes + sous-titres + musique) → render → qc → export
     → publish_prep → publish → analytics
```

Chaque transition est une fonction pure `next_actions(production) -> [Action]` calculée depuis la base. Une boucle (Celery beat, toutes les ~10 s, plus déclenchement immédiat à chaque fin d'étape) applique les actions.

### 5.2 Règles

- **Idempotence** : chaque tâche porte une `idempotency_key = hash(production_id, stage, attempt, input_hash)`. Un appel externe déjà réussi n'est jamais refait ; on relit le résultat stocké.
- **Reprise** : une étape `running` dont le worker ne bat plus (heartbeat > N minutes) repasse en `pending` avec `attempt+1`. Après `max_attempts` → `failed`, notification, production en pause.
- **Invalidation en aval** : modifier un script approuvé repasse `fact_check` et toutes les étapes suivantes en `pending` ; les ressources dont l'`input_hash` n'a pas changé (ex. segments audio identiques) sont réutilisées.
- **Validation humaine** : une étape dont `requires_approval` est vrai finit en `needs_review` ; seul un humain autorisé la passe en `completed`.
- **Annulation** : `cancelled` libère les réservations de budget et révoque les tâches Celery en cours.
- **Pas de doublons** : contrainte unique `(production_id, stage)` + verrou consultatif Postgres par production.

### 5.3 Modes d'automatisation

| Mode | Étapes avec validation obligatoire |
|---|---|
| Assisté | toutes |
| Semi-automatique | idée, script (après fact-check), export final, publication |
| Automatisé | celles imposées par `channel_policies` ; **publication publique toujours soumise à `allow_auto_publish`** |

Dans **tous** les modes : budgets actifs, permissions vérifiées, publication et dépenses limitées par les politiques. Le mode ne fait que retirer des validations *facultatives*.

---

## 6. Agents IA

### 6.1 Modèle d'exécution commun

Chaque agent est une classe Python avec : schéma d'entrée Pydantic, schéma de sortie Pydantic (envoyé à Claude via **sorties structurées** `output_config.format`), prompt système versionné (`prompt_version`), liste d'outils whitelistés, estimation de coût préalable.

- **Aucun outil shell, système de fichiers ou exécution de code** n'est exposé aux agents. Les outils sont des fonctions Python bornées (ex. `get_channel_guidelines`, `search_sources_db`) ou les outils serveur Anthropic `web_search` / `web_fetch`.
- **Mise en cache des prompts** : la « bible de chaîne » (identité, ton, consignes) est placée en tête du prompt avec `cache_control` → lectures facturées ~10 % du prix d'entrée.
- **Refus** : gestion du `stop_reason: "refusal"` et paramètre serveur `fallbacks` activé sur les modèles 5.x.
- **Traçabilité** : chaque appel crée un `agent_run` (tokens, coût, modèle, version de prompt) ; la réponse brute est archivée en asset `raw_llm`.

### 6.2 Modèles par défaut (configurables par chaîne et par agent)

| Agent | Modèle par défaut | Effort | Justification |
|---|---|---|---|
| Research | Claude Sonnet 5.5 + `web_search`/`web_fetch` | medium | Volume de lecture élevé |
| Strategy | Claude Opus 5.5 | high | Jugement éditorial |
| Scriptwriter | Claude Opus 5.5 | high | Qualité d'écriture = valeur du produit |
| Fact Checker | Claude Opus 5.5 + `web_fetch` | high | Rigueur > coût |
| Voice Producer | (pas de LLM) + Claude Haiku 5.5 pour la normalisation de prononciation | low | Tâche mécanique |
| Art Director | Claude Sonnet 5.5 (vision) | medium | Briefs visuels, revue d'images |
| Video Editor | code déterministe + Claude Sonnet 5.5 pour le découpage en scènes | medium | Le montage lui-même est du code |
| Quality Control | code (ffprobe/ffmpeg) + Claude Sonnet 5.5 (vision sur images échantillonnées) | medium | Mesures objectives d'abord |
| Publisher | Claude Sonnet 5.5 | medium | Métadonnées |
| Analytics | Claude Sonnet 5.5 | medium | Synthèse de données réelles uniquement |

Tarifs API (cache du 2026-11-03, $/million de tokens entrée/sortie) : Opus 5.5 = 4/20 · Sonnet 5.5 = 2/10 · Haiku 5.5 = 0,10/0,50. Recherche web : facturée en plus par recherche.

### 6.3 Spécificités par agent

1. **Research** — produit des `findings` reliés à des `sources` réelles (URL récupérée, extrait cité, date d'accès). Une affirmation sans source est rejetée à la validation du schéma. Aucune source n'est inventée : seules les URL effectivement retournées par `web_search`/`web_fetch` peuvent être enregistrées (vérification côté code).
2. **Strategy** — note chaque idée sur 5 critères avec justification ; propose titre provisoire, promesse, angle, structure, durée. Détection des doublons avec les idées/productions existantes de la chaîne (similarité de titres + embeddings en option).
3. **Scriptwriter** — sortie structurée par sections (hook → CTA), avec pour chaque paragraphe : texte oral, indications de narration, suggestion visuelle, références aux `findings`. Contrôles en code : durée estimée (mots/minute de la voix), répétitions, longueur de l'intro.
4. **Fact Checker** — extrait les `claims`, re-vérifie chacun contre les sources (re-fetch), attribue un statut parmi les quatre. Toute affirmation importante `unverified` ou `contradictory` bloque l'étape en `needs_review`, quel que soit le mode.
5. **Voice Producer** — découpe le script en segments (par paragraphe), appelle ElevenLabs TTS *with timestamps*, stocke audio + alignement, applique le dictionnaire de prononciation de la chaîne. Ne régénère que les segments modifiés.
6. **Art Director** — produit un plan de scènes avec briefs visuels ; sources d'images par ordre de préférence : graphiques générés en code (données, cartes, chronologies — exacts et libres de droits) → banques libres à licence vérifiée (Pexels, Pixabay, Wikimedia Commons) → génération d'images. Licence enregistrée pour chaque asset ; un asset sans licence utilisable commercialement ne peut pas entrer dans un rendu.
7. **Video Editor** — assemble la timeline : scènes alignées sur l'audio, transitions du template, sous-titres issus de l'alignement, musique (ducking automatique sous la voix), effets sonores. Produit un fichier `props.json` validé Zod → `render_job`.
8. **Quality Control** — inspecte **le fichier MP4 réel** : ffprobe (codecs, durée, résolution, fps, audio présent), `blackdetect`, `freezedetect`, `silencedetect`, loudness `ebur128` (cible −14 LUFS intégrés, crête ≤ −1 dBTP), transcription STT du rendu comparée au script (mots manquants/coupures), vérification des sous-titres (chevauchements, durée minimale, longueur de ligne), échantillonnage d'images analysé en vision. Verdict impossible sans ces mesures.
9. **Publisher** — génère titres (plusieurs variantes), description avec sources, tags, chapitres (depuis les sections et l'alignement audio), miniature (composition Remotion `still` + image), paramètres (confidentialité, divulgation de contenu synthétique, audience « conçu pour les enfants »). Upload **reprenable** (resumable upload) ; publication conditionnée à `channel_policies`.
10. **Analytics** — interroge YouTube Analytics API ; stocke des instantanés datés ; les recommandations citent les chiffres exacts utilisés. Si une métrique n'est pas accessible (ex. revenus sans le scope monétaire), elle est marquée `null` + raison, jamais estimée.

---

## 7. Production audiovisuelle

### 7.1 Audio
- ElevenLabs TTS (endpoint avec timestamps) ; modèle choisi par profil de voix (qualité vs coût).
- Post-traitement FFmpeg : normalisation `loudnorm` deux passes, concaténation, silences de respiration configurables.
- Musique : bibliothèque de pistes **à licence vérifiée** importée par l'utilisateur ou générée (ElevenLabs Music, à valider). Effets sonores : ElevenLabs Sound Effects ou bibliothèque libre.

### 7.2 Templates Remotion (`packages/video-templates`)
- Compositions paramétrées : `Explainer16x9`, `Short9x16`, `Thumbnail` (still), plus composants : titre animé, citation, chiffre clé, graphique (barres/lignes), carte, chronologie, Ken Burns sur image, sous-titres karaoké, lower-third, transitions.
- Identité de chaîne injectée via props (couleurs, polices, logo).
- Le **même paquet** sert au `<Player>` de prévisualisation dans la PWA (aucun coût de rendu pour itérer depuis l'iPad) et au worker de rendu.

### 7.3 Worker de rendu
- Boucle : réserve un `render_job` (`SKIP LOCKED`), télécharge les assets, `renderMedia()` (H.264, AAC, `+faststart`), heartbeat + progression en base, upload R2, met à jour le job.
- Concurrence et timeouts configurables ; un job orphelin est repris automatiquement.
- Estimation : un rendu 1080p de 10 min prend de l'ordre de 10 à 40 min sur 4–8 vCPU selon la complexité (à mesurer en Phase 4).

### 7.4 Montée en charge
Si le volume dépasse quelques vidéos/jour : plusieurs workers horizontaux, puis Remotion Lambda (AWS) qui parallélise le rendu par segments. L'interface `RenderBackend` rend ce changement local.

---

## 8. Frontend (PWA)

- **Navigation** : les 15 sections demandées. Sur iPad : barre latérale repliable, cibles tactiles ≥ 44 px, mode sombre par défaut, typographie Inter/Geist, animations discrètes (`prefers-reduced-motion` respecté).
- **Production Center** : vue pipeline par production (étapes, statut, coût, durée), actions *Valider / Rejeter / Relancer / Reprendre / Annuler*, mises à jour en direct via Supabase Realtime.
- **Script Studio** : éditeur par sections, affichage des `claims` et de leurs statuts en marge, diff entre versions.
- **Prévisualisation** : Remotion `<Player>` ; lecture du MP4 final depuis une URL signée ; téléchargement direct.
- **PWA** : installable sur l'écran d'accueil iPad ; Web Push (iOS ≥ 16.4, app installée) pour « validation requise », « rendu terminé », « budget atteint ». Pas de mode hors-ligne pour les actions d'écriture (la source de vérité est serveur) ; lecture du cache pour le tableau de bord.
- **Aucune clé API** dans le bundle : seule la clé publishable Supabase (conçue pour être publique, protégée par la RLS) et l'URL de l'API.

---

## 9. Transverse

### 9.1 Gestion des coûts
1. Avant toute tâche payante : estimation (tokens via `count_tokens`, caractères TTS, nombre d'images, minutes de rendu).
2. **Réservation atomique** sur tous les budgets concernés (production, chaîne, jour, mois, workspace) dans une transaction. Refus → étape `needs_review` avec motif « budget ».
3. Après exécution : `cost_event` réel (tokens retournés par l'API, caractères facturés), règlement de la réservation.
4. Alertes à X % ; arrêt automatique si `hard_stop`.
5. Tableau des tarifs fournisseurs versionné en base (`provider_prices`) — mis à jour manuellement, jamais déduit.

### 9.2 Sécurité
- Secrets uniquement côté serveur (variables d'environnement de l'hébergeur ; Supabase Vault pour les jetons par chaîne).
- Authentification Supabase (email + lien magique / passkeys) ; FastAPI vérifie le JWT à chaque requête.
- Validation Pydantic de toutes les entrées ; tailles de fichiers et types MIME bornés à l'upload.
- Limitation de débit (par utilisateur et par IP) sur l'API ; CORS restreint au domaine de la PWA.
- Appels FFmpeg avec liste d'arguments (jamais de shell), chemins générés par le serveur.
- Contenus web récupérés par les agents traités comme **données non fiables** (prompt injection) : ils ne peuvent déclencher aucune action, seulement alimenter des champs typés.
- Journal d'audit pour toute action sensible (publication, budget, suppression, OAuth).
- Sauvegardes : PITR Supabase (plan Pro) + réplication du bucket R2 critique.

### 9.3 Observabilité
Logs JSON structurés (corrélés par `production_id`), Sentry (front + back), métriques de files Celery (Flower), tableau des coûts.

### 9.4 Conformité YouTube et droits
- Champ de divulgation « contenu modifié ou synthétique » renseigné par défaut quand des visuels réalistes générés ou une voix de synthèse imitant une personne réelle sont utilisés.
- Garde-fous anti-« contenu inauthentique » : limite de publications par jour et par chaîne, score de similarité avec les vidéos précédentes, exigence d'une valeur éditoriale (sources, angle) — le système doit produire des vidéos originales, pas des déclinaisons en masse.
- Voix clonées : uniquement des voix dont l'utilisateur détient les droits.
- Aucune ressource sans licence enregistrée n'entre dans un rendu.

---

## 10. Déploiement cible

| Composant | Hébergement recommandé | Remarque |
|---|---|---|
| PWA | Vercel (plan Pro pour un usage commercial) | Ou Cloudflare Pages |
| API + workers Celery | Railway, Render ou Fly.io (conteneurs Docker) | Un service API, un service worker par file |
| Worker de rendu | Machine CPU dédiée (ex. Hetzner CCX / Fly performance) | Le rendu est le poste de calcul principal |
| Postgres/Auth/Realtime/Vault | Supabase (plan Pro) | PITR, pas de mise en pause |
| Redis | Upstash ou Redis managé de l'hébergeur | Broker seulement |
| Fichiers média | Cloudflare R2 | Sans frais de sortie |

---

## 11. Services externes nécessitant compte ou clé

| Service | Nécessaire pour | Type d'accès | Bloquant dès |
|---|---|---|---|
| Supabase | Base, auth, temps réel | Projet + clés (URL, publishable, service role) | Phase 2 |
| Anthropic (Claude Platform) | Tous les agents | Clé API (Console) | Phase 3 |
| ElevenLabs | Narration, SFX, (musique) | Clé API + abonnement adapté au volume | Phase 4 |
| Fournisseur d'images | Illustrations générées | À choisir (ex. FLUX/Black Forest Labs, Google Imagen, OpenAI Images) | Phase 4 |
| Pexels / Pixabay | Images et vidéos libres | Clés API gratuites | Phase 4 (optionnel) |
| Cloudflare R2 | Stockage média | Compte + clés S3 | Phase 4 |
| Google Cloud (YouTube Data API v3 + Analytics API) | Publication, statistiques | Projet GCP, écran de consentement OAuth, **vérification de l'app + audit YouTube API** pour les uploads publics et l'augmentation de quota | Phase 6 (démarrer les démarches **dès la Phase 2**, délais de plusieurs semaines) |
| Remotion | Rendu | Licence entreprise si > 3 personnes | Phase 4 |
| Vercel, hébergeur conteneurs, Upstash | Déploiement | Comptes | Phase 7 (dev local avant) |
| Sentry | Observabilité | Compte (gratuit au départ) | Phase 7 |

---

## 12. Avantages, limites et risques

### Avantages
- État du pipeline entièrement en base → reprises fiables, audit complet, pas de « boîte noire ».
- Aucun code généré par IA exécuté : surface d'attaque minimale.
- Prévisualisation sans coût de rendu depuis l'iPad.
- Coûts mesurés et plafonnés avant chaque dépense.
- Fournisseurs (images, rendu, stockage) derrière des interfaces remplaçables.

### Limites
- Deux runtimes (Python + Node) à maintenir.
- Le rendu Remotion est lent sur CPU : débit limité par le nombre de workers.
- La qualité visuelle dépend fortement des templates : il faudra investir dans leur conception.
- Les quotas et l'audit YouTube limitent la publication automatique tant que l'audit n'est pas obtenu.

### Risques

| Risque | Impact | Mitigation |
|---|---|---|
| Audit YouTube API refusé/retardé | Uploads restés privés | Démarches anticipées ; mode « prêt à publier » (export + métadonnées) utilisable sans publication API |
| Démonétisation pour contenu inauthentique | Revenu nul | Garde-fous §9.4, validation humaine par défaut sur la publication |
| Hallucinations factuelles | Réputation, risque juridique | Fact-checker bloquant, sources obligatoires, revue humaine des claims importants |
| Dérive des coûts (boucles de retries, gros contextes) | Budget | Réservations, `max_attempts`, caps par production |
| Droits d'auteur (images, musique, voix) | Réclamations Content ID, retraits | Licence obligatoire par asset, sources libres vérifiées |
| Évolution des API/prix fournisseurs | Pannes, surcoûts | Adaptateurs, tests d'intégration contractuels, table de prix versionnée |
| Projet hébergé dans le dépôt d'un bot WhatsApp | Confusion, CI inadaptée | Migration vers un dépôt dédié avant Phase 2 |

---

## 13. Coûts prévisionnels (estimations à confirmer)

> Ordres de grandeur pour planifier, **pas des chiffres mesurés**. Les tarifs Claude proviennent de la grille Anthropic en cache (2026-11-03) ; les tarifs ElevenLabs, images et hébergement sont à revérifier au moment de l'abonnement. Le coût réel sera mesuré en Phase 3–4 via `cost_events`.

### 13.1 Coût variable par vidéo de ~10 minutes (~1 500 mots, ~9 000 caractères)

| Poste | Hypothèse | Estimation |
|---|---|---|
| Research (Sonnet 5.5 + ~20 recherches web) | ~150 k tokens entrée, 10 k sortie | 0,40 – 0,80 $ |
| Strategy + Script (Opus 5.5, 2 révisions) | ~80 k entrée, 25 k sortie | 0,80 – 1,50 $ |
| Fact-check (Opus 5.5 + fetch) | ~120 k entrée, 10 k sortie | 0,70 – 1,20 $ |
| Art direction, montage, publication, QC vision (Sonnet 5.5) | ~150 k entrée, 20 k sortie | 0,50 – 1,00 $ |
| **Sous-total Claude** | avec cache de la bible de chaîne | **≈ 2,5 – 4,5 $** |
| Narration ElevenLabs | ~9 000 caractères | ≈ 1 – 3 $ (selon plan et modèle) |
| Images générées | 30–60 images | ≈ 1 – 4 $ (0 $ si banques libres / graphiques code) |
| Musique / SFX | selon source | 0 – 1 $ |
| Rendu | ~20–40 min CPU | ≈ 0,10 – 0,50 $ |
| Stockage + sortie (R2) | ~1–3 Go/vidéo, rétention | < 0,10 $ |
| **Total par vidéo** | | **≈ 5 – 13 $** |

Un Short (≤ 60 s) coûte typiquement 5 à 10 fois moins.

### 13.2 Coûts fixes mensuels (indicatifs)

| Poste | Estimation |
|---|---|
| Supabase Pro | ~25 $ |
| Vercel Pro | ~20 $ |
| API + workers (conteneurs) | 20 – 60 $ |
| Worker de rendu dédié | 30 – 100 $ |
| Redis managé | 0 – 10 $ |
| ElevenLabs (abonnement selon volume) | 22 – 99 $+ |
| Remotion (si licence entreprise) | selon grille Remotion |
| **Total fixe** | **≈ 120 – 300 $/mois** hors licence Remotion |

Exemple : 3 chaînes × 3 vidéos longues/semaine ≈ 39 vidéos/mois → ≈ 200 – 500 $ variables + fixes.

---

## 14. Dépendances principales

- **Front** : next, react, tailwindcss, shadcn/ui (Radix), @tanstack/react-query, @supabase/supabase-js, @supabase/ssr, @serwist/next, @remotion/player, zod, recharts (graphiques analytics).
- **API/agents** : fastapi, uvicorn, pydantic, pydantic-settings, sqlalchemy 2 + asyncpg, alembic *ou* migrations Supabase (choix : migrations Supabase SQL comme source unique), celery, redis, anthropic, elevenlabs, httpx, google-api-python-client, google-auth-oauthlib, boto3 (R2), slowapi (rate limiting), structlog, sentry-sdk, pytest, respx (mocks HTTP).
- **Rendu** : remotion, @remotion/renderer, @remotion/bundler, @aws-sdk/client-s3, pg, zod.
- **Outillage** : pnpm, uv, ruff, mypy, eslint, prettier, vitest, playwright, docker compose.
