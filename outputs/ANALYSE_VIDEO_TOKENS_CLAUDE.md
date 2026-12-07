# Analyse : vidéo « Économiser ses tokens Claude » (YouTube IUTmHQh99eY)

**Date :** 2026-12-07
**Source :** transcription collée par l'utilisateur. YouTube refuse le conteneur cloud (bot check) et le Skool est inaccessible depuis le cloud.
**Méthode :** chaque affirmation est confrontée à la doc officielle actuelle (code.claude.com, platform.claude.com), puis à tes projets (JARVIS/HA, Battle Analyser, Eressea, méthode Cowork, infra .126/.134/.178).

---

## 1. Verdict global (TL;DR)

**Intérêt de la vidéo : moyen.** Les principes de base sont justes et utiles pour un débutant. Pour toi, environ 60 % est déjà en place (handoff `/CTX`, BRAINs, une session par projet). Plusieurs chiffres sont faux ou datés : les prix, le seuil d'auto-compact, « MCP le plus cher », la portée des mods. L'outil phare (« garder le cache chaud ») est un gain marginal dans ton usage, et contre-productif s'il tourne la nuit.

**Les vrais gains pour toi ne sont pas dans la vidéo.** Ils sont dans ton propre setup :

| # | Action | Gain estimé | Effort |
|---|---|---|---|
| 1 | Alléger tes *userPreferences* (≈5 000 tokens chargés à chaque conversation, mots de passe en clair inclus) | **Élevé** : sécurité, clarté du contexte, tokens fixes | 30 min |
| 2 | Désactiver les plugins inutiles (finance, data, design) et les 11 MCP en échec | Moyen : contexte de démarrage plus léger, moins de bruit | 10 min |
| 3 | Basculer les tâches routinières sur Ollama 3090 via n8n (0 quota Claude) | **Élevé** pour les tâches répétitives | 1 à 2 jours |
| 4 | Statusline avec quota 5 h / 7 j et % de contexte (natif, sans mod) | Moyen : visibilité permanente | 15 min |
| 5 | Scripts `claude -p --bare --model haiku` pour les routines (pipeline Battle Analyser, checks HA) | Moyen | 1/2 journée |
| 6 | Filtrer les sorties d'outils (HA, Supabase, SSH) avant qu'elles entrent dans le contexte | Moyen à élevé sur les longues sessions HA | Au fil de l'eau |

---

## 2. Vérification point par point de la vidéo

| Affirmation de la vidéo | Verdict | Réalité actuelle (doc 12/2026) |
|---|---|---|
| Deux plafonds d'abonnement : 5 h et 7 jours | ✅ Vrai | Visibles via `/usage` et exposés dans la statusline (`rate_limits.five_hour` / `seven_day`) |
| Chaque message relit tout le contexte | ✅ Vrai, mais adouci par le cache | Le cache facture les relectures à 0,05× (Opus 5.5 et Sonnet 5.5) au lieu de 1× |
| La sortie coûte 5× l'entrée | ✅ Vrai | Opus 5.5 : 4 $ / 20 $ ; Sonnet 5.5 : 2 $ / 10 $ ; Haiku 5.5 : 0,10 $ / 0,50 $ par million de tokens |
| Prix : « Haiku 0,10 $, Sonnet 3.5 3 $, Opus 3 15 $ (2× Sonnet) » | ⚠️ Daté / incohérent | Haiku 5.5 = 0,10 $ ✔. Sonnet 5.5 = 2 $ et Opus 5.5 = 4 $ en entrée. Opus n'est plus « hors de prix » : seulement 2× Sonnet |
| Un sujet par discussion | ✅ Vrai | Coût et qualité : le contexte pollué dégrade les réponses |
| Handoff vers une nouvelle discussion | ✅ Vrai | **Tu le fais déjà** via `/CTX` |
| Auto-compact vers 80 % | ❌ Faux | Sur les modèles 1M, la fenêtre « auto » vaut 400K et la compaction part vers ~367K. Réglable via `/autocompact`, `autoCompactWindow` ou `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. (Tu viens de lancer `/autocompact auto all` : réglage par défaut, c'est cohérent.) |
| `/compact` avec consigne de focus | ✅ Vrai | `/compact focus on <X>` |
| Consignes récurrentes dans CLAUDE.md | ✅ Vrai | Chargé une fois, mis en cache. Le modifier en cours de session n'invalide pas le cache |
| Cache : TTL 1 h | ✅ Vrai **sur abonnement** | Conversation principale = 1 h, sous-agents = 5 min. Avec clé API ou crédits pay-as-you-go = 5 min. Réglable via `promptCacheTtl` |
| Changer de modèle casse le cache | ✅ Vrai | Chaque modèle a son propre cache. Choisir le modèle **avant** de commencer. Changer d'effort n'invalide pas sur Opus 5.5 ni Sonnet 5.5 |
| Compacter après une pause = trop tard | ✅ Vrai | La compaction relit tout le contexte, donc un cache froid est payé plein pot |
| `/skill-doctor` | ✅ Existe | Coût et usage par skill, skills jamais invoqués (v2.1.252+) |
| Les skills inutilisés coûtent cher | ⚠️ Exagéré | Seule la description est chargée (≤1 536 caractères/skill, ~450 tokens pour tout un set typique). Le SKILL.md complet n'est chargé qu'à l'usage. `disable-model-invocation: true` les retire du contexte |
| Préférer officiel > CLI > API > MCP (« MCP le plus cher ») | ⚠️ Daté | Le *tool search* est actif par défaut : seuls les noms des outils MCP sont chargés, les schémas à la demande. Le CLI reste plus léger. **Le vrai coût, c'est la taille des réponses d'outils** (et ça, c'est juste) |
| Lancer Claude en script sans lire la réponse | ✅ Vrai | `claude -p "..." --model claude-haiku-5-5 --bare` : `--bare` saute hooks, skills, MCP et CLAUDE.md, donc démarrage minimal. `--max-budget-usd` pour plafonner |
| Les mods fonctionnent dans le terminal **et** claude.ai | ⚠️ Partiel | Les mods tournent dans le CLI, l'onglet Code de Desktop et VS Code. **Pas d'affichage sur claude.ai/mobile** |
| Mod « cache chaud » : ping toutes les 55 min, nombre limité | ⚠️ Fonctionne, gain discutable | Voir §3 |

---

## 3. Le mod « cache chaud » : faut-il l'adopter ?

Le calcul ci-dessous suppose Opus 5.5 au tarif API, utilisé comme approximation du quota d'abonnement. Une écriture 1 h coûte 2× le prix d'entrée, une lecture 0,05×. Un ping ajoute environ 300 tokens de réponse et 400 tokens d'historique.

| Contexte de la session | Reprise à froid | 1 ping | Pings « rentables » avant reprise | Handoff (base ~30K) |
|---|---|---|---|---|
| 50K | 0,40 $ | 0,019 $ | ≤ 21 | 0,24 $ |
| 150K | 1,20 $ | 0,039 $ | ≤ 31 | 0,24 $ |
| 400K | 3,20 $ | 0,089 $ | ≤ 36 | 0,24 $ |

**Conclusion :**
- Mathématiquement, un ping coûte peu. Le mod est rentable **seulement si tu reprends réellement la session** dans les heures qui suivent.
- **Le handoff reste meilleur** dès que tu continues longtemps. Chaque message suivant relit 30K au lieu de 150 à 400K, soit 5 à 13× moins par message.
- Les pings sont de vrais tours de modèle. Ils consomment ta fenêtre de 5 h pendant que tu es absent et polluent l'historique (« ok, je suis là »).
- La nuit ou en fin de journée : **jamais de keep-warm**. Fais `/CTX` (ton handoff) et repars propre le lendemain.
- **Pour toi : pas prioritaire.** Ta méthode `/CTX` couvre déjà le cas. Ce mod n'aurait d'utilité qu'au cas « pause déjeuner sur une grosse session Battle Analyser à 300K ».

---

## 4. Application à tes projets

### 4.1 Méthode Claude / Cowork (impact transversal, le plus gros gain)
- **Tes *userPreferences* font environ 5 000 tokens.** Elles sont injectées dans **chaque** conversation, y compris celles sans rapport (comme celle-ci, dans le cloud). Elles contiennent :
  - l'état de 4 projets, la table d'infra complète, les procédures SSH ;
  - **des mots de passe en clair** (Proxmox, TrueNAS, NAS, caméras, eressea). Ils partent dans chaque session, chaque sous-agent, chaque export de conversation. **Risque de sécurité réel, à traiter en priorité.**
- **Action :** réduire les préférences à environ 300 à 500 tokens : langue, style, protocole READ→COMPARE→PATCH, règle `/CTX`, « lis le BRAIN du projet concerné ». Le reste va dans :
  - les `BRAIN.md` / `CLAUDE.md` par projet, déjà en place ;
  - un fichier infra (IP, rôles) lu uniquement quand on travaille sur l'infra : le skill `infra-toolkit:infra` existe déjà ;
  - **les secrets hors du prompt** : clés SSH déjà utilisées ; pour le reste, un coffre (Bitwarden/Vaultwarden, ou `.env` local lu par les scripts, jamais collé dans un prompt). Change ensuite ces mots de passe, ils ont circulé.
- **Plugins chargés inutilement** dans cette session : finance (SOX, journal entries…), data (Snowflake, BigQuery…), design (Figma, Asana, Linear, Notion, Slack…), dont **11 MCP en échec de connexion** à chaque démarrage. Désactive-les. Ensuite lance `/skill-doctor` sur le PC .126 pour repérer tes skills jamais utilisés.
- **Skills « auto-trigger systématique »** (`brief-optimizer` « à chaque brief », `code-guardian` « à chaque .py ») : utiles, mais chaque déclenchement charge le SKILL.md complet, qui reste ensuite dans le contexte. Vérifie leur coût réel dans `/skill-doctor`.

### 4.2 JARVIS (Home Assistant)
- Point juste de la vidéo : **les grosses réponses d'outils restent dans tout le fil.** Un `get_states` HA, un log complet ou un `cat` de `configuration.yaml` peuvent faire 20 à 100K tokens, relus ensuite.
- **Action :** via SSH, toujours filtrer (`grep`, `jq`, `tail -n 50`, `ha core logs | grep -i error | tail`). Faire évoluer `jarvis-toolkit:ha-logs` pour qu'il renvoie un résumé filtré et non un dump. Pour l'API HA, interroger une entité ou un domaine précis, jamais l'état global.
- Une session = un sujet HA (une automatisation, un dashboard). Ne pas enchaîner « miroir RPi » puis « Frigate » dans le même fil.

### 4.3 Battle Analyser (Next.js / Supabase / pipeline Python)
- Ce sont les sessions les plus longues. Les lots 147 à 166 en une session : c'est exactement le cas « contexte énorme ».
- **Actions :**
  - un lot ou un petit groupe de lots par session, puis `/CTX` ou `/compact focus on <lot suivant + décisions>` ;
  - requêtes Supabase avec colonnes et `LIMIT` explicites (8 000 unités en sortie, c'est une catastrophe de contexte) ;
  - pipeline `run_pipeline.py` + vérifs : candidat idéal pour `claude -p --bare --model claude-haiku-5-5` en script, ou **sans Claude du tout** (simple script, avec Claude seulement si erreur).
- Garder **un seul modèle par session** (Opus 5.5 par défaut), et déléguer le grep et la lecture de fichiers à des sous-agents plus légers plutôt que de basculer de modèle.

### 4.4 Eressea Sandbox
- Correctif `equipment.lua` : tâche courte et ciblée → session dédiée, BRAIN lu en premier, rien d'autre.
- Les CR (rapports de tour) sont volumineux. Ne jamais les coller entiers : extraire la section utile par script.

### 4.5 Ton atout que la vidéo ignore : Ollama RTX 3090 (.178) + n8n (.134)
- Toute routine sans besoin de raisonnement de haut niveau peut tourner **à 0 quota Claude** : tri de fichiers, résumés de logs HA, classification, extraction de données CR, rapports quotidiens.
- **Architecture proposée :** n8n (cron) → Ollama (`qwen2.5-coder:14b` ou `mistral-small3.2:24b`) → résumé court → notification HA ou fichier. Claude n'intervient que sur anomalie, via `claude -p` sur .126.
- C'est l'équivalent, en mieux, du « petit script qui range le dossier Téléchargements » de la vidéo.

---

## 5. Statusline : la partie utile du « mod », en natif

Pas besoin du mod du Skool. La statusline native de Claude Code reçoit en JSON :
- `rate_limits.five_hour.used_percentage` / `resets_at` et la même chose pour `seven_day` (abonnés Pro, Max et Ultra, après la première réponse) ;
- le modèle, le coût et l'usage du contexte.

À mettre en place sur le PC .126 via `/statusline` (ou `~/.claude/settings.json` → `statusLine`). Il manque seulement l'indicateur « fraîcheur du cache » : on peut l'approximer avec l'horodatage du dernier message, puisque le TTL est d'1 h sur abonnement. Je peux l'écrire à ta demande.

---

## 6. Le Skool : ce qu'on peut en attendre

- **Non consulté** : session dans Brave, sur ton PC, inaccessible depuis un conteneur cloud.
- D'après la vidéo, il contient : (1) le guide d'installation du mod (statusline + keep-warm), (2) le résumé des conseils, (3) des leçons sur son « OS IA » (organisation de fichiers, dashboard skills et connecteurs, compteur d'usage par skill, tests de santé des connecteurs).
- **Valeur estimée pour toi :**
  - Guide du mod : **faible**. La statusline native couvre l'affichage ; le keep-warm est marginal (§3).
  - « OS IA » : **moyenne**. Ton système BRAIN + `.claude/` + skills + `/CTX` est déjà de ce niveau. Seule idée réellement nouvelle : le **monitoring de santé des connecteurs** (HA token, n8n API, SSH, Supabase), faisable chez toi en un workflow n8n avec notification HA.
  - Compteur d'usage par skill : **natif** désormais via `/skill-doctor`.
- **Pour aller plus loin :** colle ici le plan du Classroom et le guide du mod, ou relance depuis Claude Desktop sur ton PC avec l'extension Claude in Chrome dans Brave. J'en extrairai ce qui n'est pas déjà couvert.

---

## 7. Plan d'action recommandé (ordre)

1. **Aujourd'hui (30 min)** : purger les mots de passe et l'état des projets des *userPreferences*, garder un noyau de 300 à 500 tokens, puis changer les mots de passe exposés.
2. **Aujourd'hui (10 min)** : désactiver les plugins finance, data et design, et lancer `/skill-doctor` sur .126.
3. **Cette semaine (15 min)** : statusline avec quota 5 h / 7 j et % de contexte.
4. **Cette semaine** : discipline de session (un sujet, un modèle, `/CTX` avant pause longue ou nuit, `/compact focus …` en cours de route).
5. **Ce mois** : workflows n8n + Ollama pour les routines, `claude -p --bare --model claude-haiku-5-5` pour les cas qui exigent Claude, et monitoring de santé des connecteurs.
6. **Optionnel** : mod keep-warm, uniquement si tu constates souvent des reprises de grosses sessions après 1 à 2 h de pause.

---

## Sources
- https://code.claude.com/docs/en/context-window.md
- https://code.claude.com/docs/en/model-config.md (auto-compact)
- https://code.claude.com/docs/en/statusline.md
- https://code.claude.com/docs/en/costs.md
- https://code.claude.com/docs/en/skills.md · https://code.claude.com/docs/en/plugins/measure.md (`/skill-doctor`)
- https://code.claude.com/docs/en/plugins/mods/overview.md
- https://code.claude.com/docs/en/prompt-caching.md
- https://code.claude.com/docs/en/mcp.md (tool search)
- https://code.claude.com/docs/en/headless.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
