# KEN MEDIA FACTORY — Roadmap

> Statut au 2026-12-11 : **Phase 1 terminée (documents)**. Aucune fonctionnalité n'est implémentée.
> Chaque phase se termine par des **critères de sortie testés**. Une phase n'est pas « terminée » tant qu'un critère n'est pas démontré.

## Principe d'ordonnancement

Le cahier des charges impose de ne pas développer de fonctionnalités secondaires avant que le pipeline principal fonctionne. La roadmap insère donc une **tranche verticale** (« première vidéo de bout en bout ») dès que les fondations existent : un pipeline minimal mais réel, de l'idée au MP4 contrôlé, avant d'enrichir chaque agent.

```
P1 Audit ──▶ P2 Fondations ──▶ P3 IA (texte) ──▶ P4 Audio/Vidéo ──▶ ★ Jalon : 1re vidéo E2E
                                                                  │
                         P7 Optimisation ◀── P6 YouTube ◀── P5 QC & Export
```

---

## Phase 1 — Audit et architecture ✅

- [x] Audit de l'environnement et des versions
- [x] Architecture, décisions, schéma de données (`ARCHITECTURE.md`)
- [x] Roadmap, dépendances, services externes, risques, coûts

**Décisions attendues de l'utilisateur avant la Phase 2** : voir §« Questions ouvertes » en bas.

---

## Phase 2 — Fondations

**Objectif** : monorepo exécutable, base de données sécurisée, authentification, tableau de bord et gestion des chaînes réels.

| # | Tâche | Détail |
|---|---|---|
| 2.1 | Dépôt et monorepo | pnpm workspaces + uv ; lint, format, typecheck ; CI GitHub Actions (lint + tests) |
| 2.2 | Environnement local | `docker compose` : Postgres/Supabase local, Redis, API, worker ; `.env.example` complet et commenté |
| 2.3 | Schéma SQL | Migrations Supabase pour toutes les tables de l'§4 ; enums ; index ; **politiques RLS** |
| 2.4 | Auth | Supabase Auth (lien magique + passkey) ; middleware Next ; vérification JWT dans FastAPI |
| 2.5 | API socle | FastAPI : santé, workspaces, membres, chaînes (CRUD + archivage + suppression confirmée), marque, voix, politiques ; OpenAPI → types TS (`packages/contracts`) |
| 2.6 | PWA socle | Next.js 16, shell de navigation 15 sections, dark mode, manifest + service worker (Serwist), installable sur iPad |
| 2.7 | Tableau de bord | Indicateurs réels issus de la base (chaînes, productions, coûts du mois) — valeurs à zéro tant qu'il n'y a pas de données, **aucune donnée fictive** |
| 2.8 | Gestion des chaînes | Écrans créer / modifier / archiver / supprimer ; identité éditoriale et visuelle |
| 2.9 | Démarches externes | Lancer la création du projet Google Cloud + écran de consentement OAuth + demande d'audit YouTube API (délais longs) |

**Critères de sortie**
- Tests RLS automatisés : un utilisateur du workspace A ne lit/écrit **aucune** ligne du workspace B (tests pgTAP ou pytest sur chaque table).
- Tests API (pytest) sur le CRUD des chaînes, y compris refus d'accès et validation des entrées.
- Test E2E Playwright en viewport iPad (1024×1366, Safari/WebKit) : connexion → création d'une chaîne → archivage.
- Lighthouse PWA : installable.

---

## Phase 3 — Intelligence artificielle (pipeline texte)

**Objectif** : de l'idée au script vérifié, avec orchestrateur, budgets et suivi temps réel.

| # | Tâche |
|---|---|
| 3.1 | Client Claude commun : sorties structurées, cache de prompts, gestion refus/fallbacks, comptage tokens, `agent_runs`, `cost_events` |
| 3.2 | Module budget : estimation, réservation atomique, règlement, alertes, arrêt |
| 3.3 | Orchestrateur : machine à états, idempotence, heartbeats, reprises, invalidation en aval, validations humaines, annulation |
| 3.4 | Celery : files `llm`, `media`, `publish` ; beat ; timeouts |
| 3.5 | Agents Research, Strategy, Scriptwriter, Fact Checker |
| 3.6 | UI : Research Center, Content Ideas, Script Studio (édition + claims), Production Center (pipeline live via Realtime), AI Agents (historique des runs, coûts) |

**Critères de sortie**
- Tests unitaires de la machine à états (toutes transitions, reprise après crash simulé, idempotence : relancer une tâche terminée ne refait aucun appel externe).
- Tests budget : une tâche dont l'estimation dépasse le plafond est refusée **avant** l'appel ; concurrence (deux réservations simultanées) correcte.
- Tests d'agents avec API mockée (schémas, rejet d'une source non retournée par les outils).
- **Un test réel** (clé Anthropic requise) : idée → script vérifié pour une chaîne de test, coût mesuré et affiché.

---

## Phase 4 — Production audiovisuelle

| # | Tâche |
|---|---|
| 4.1 | Intégration ElevenLabs : voix, TTS avec timestamps, dictionnaires de prononciation, régénération partielle |
| 4.2 | Stockage R2 : upload, URL signées, organisation `workspace/channel/production/` |
| 4.3 | `ImageProvider` (fournisseur choisi) + banques libres (Pexels/Pixabay/Wikimedia) avec enregistrement de licence |
| 4.4 | `packages/video-templates` : `Explainer16x9`, `Short9x16`, `Thumbnail` + composants (titres, chiffres, graphiques, Ken Burns, sous-titres) |
| 4.5 | Agents Voice Producer, Art Director, Video Editor |
| 4.6 | Worker de rendu Node : file `render_jobs`, heartbeats, reprise, upload |
| 4.7 | UI : Voice Studio, Visual Studio, Video Editor (timeline + Remotion Player), Asset Library |

**Critères de sortie**
- Tests de rendu automatisés : rendu d'une composition de test → ffprobe confirme durée, codecs, résolution, piste audio.
- Mesure documentée du temps de rendu (1, 5, 10 min) sur la machine cible.
- Un asset sans licence commerciale est refusé par le Video Editor (test).

### ★ Jalon — première vidéo de bout en bout
Une idée réelle → MP4 téléchargeable depuis l'iPad, coût total mesuré, chaque étape tracée. Démonstration filmée/consignée dans `docs/milestones/`.

---

## Phase 5 — Contrôle qualité et export

| # | Tâche |
|---|---|
| 5.1 | Contrôles FFmpeg : ffprobe, blackdetect, freezedetect, silencedetect, ebur128 (−14 LUFS / −1 dBTP) |
| 5.2 | STT du rendu (ElevenLabs Scribe ou Whisper) comparé au script : coupures, mots manquants |
| 5.3 | Contrôle sous-titres (chevauchements, durées, longueur de ligne) ; vision sur images échantillonnées |
| 5.4 | Rapport QC (UI + PDF/JSON), verdict, liens vers les instants problématiques |
| 5.5 | Exports : MP4, SRT/VTT, miniature, pack métadonnées, ZIP |

**Critères de sortie** : vidéos de test volontairement défectueuses (écran noir injecté, silence, désynchronisation, clipping) → chacune détectée par le QC (tests automatisés). Aucune vidéo marquée conforme sans rapport de mesures.

---

## Phase 6 — YouTube

| # | Tâche |
|---|---|
| 6.1 | OAuth 2.0 (scopes upload, readonly, analytics) ; jetons dans Supabase Vault ; révocation |
| 6.2 | Agent Publisher : titres, description sourcée, tags, chapitres, miniature, divulgation synthétique |
| 6.3 | Upload reprenable, programmation, gestion du quota (compteur d'unités en base) |
| 6.4 | Agent Analytics : instantanés quotidiens, rapports, recommandations basées uniquement sur des données réelles |
| 6.5 | UI : Publishing (validation, calendrier), Analytics |

**Critères de sortie** : upload réel en **privé** sur une chaîne de test ; reprise d'un upload interrompu ; lecture des statistiques réelles d'une vidéo existante. Publication publique automatique seulement après obtention de l'audit Google.

---

## Phase 7 — Optimisation et mise en production

- Performance (cache, pagination, taille du bundle iPad), rendu parallèle si besoin.
- Revue de sécurité (OWASP ASVS niveau 2 ciblé), rate limiting, en-têtes, rotation des secrets.
- Observabilité : Sentry, Flower, alertes coûts/échecs.
- Sauvegardes et procédure de restauration testée.
- Déploiement (Vercel + conteneurs + Supabase Pro + R2), environnements staging/production.
- Documentation utilisateur et d'exploitation.

**Critères de sortie** : restauration de sauvegarde testée ; tests E2E verts sur staging ; runbook incidents.

---

## Questions ouvertes (décisions de l'utilisateur)

1. **Dépôt** : créer un dépôt dédié `ken-media-factory` (recommandé) ou rester dans `Knightbot-MD` ?
2. **Structure juridique** : entreprise de plus de 3 personnes ? (licence Remotion)
3. **Fournisseur d'images** : préférence parmi FLUX, Imagen, OpenAI Images, ou banques libres uniquement au départ ?
4. **Langues** des premières chaînes (impacte voix et modèles TTS).
5. **Budget mensuel cible** pour calibrer les plafonds par défaut.
6. **Hébergement** : accord pour Vercel + Railway/Fly + Supabase Pro + Cloudflare R2 ?
7. **Utilisateurs** : vous seul au départ, ou une équipe (rôles) ?
