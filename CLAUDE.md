# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Vue d'ensemble

Monorepo **npm workspaces** regroupant les widgets « clients » de Blick (sondage, calendrier, quiz, tinder…), un backend d'administration, et des packages partagés. Chaque widget est une app **Vite + React 19** indépendante qui se build en iframe légère embarquée dans les pages éditoriales. Le backend est le dashboard qui crée/édite ces widgets. Toutes les données transitent par **Firestore** (collection `widgets`).

## Commandes

Tout se lance depuis la racine (les dépendances et les liens de packages locaux sont gérés par les workspaces) :

```bash
npm install                 # à la racine — installe tout et lie @rms/ui, @rms/services, @rms/widget-model
npm run dev:<app>           # dev server Vite (ex: dev:poll, dev:backend, dev:quiz)
npm run build:<app>         # build double → apps/<app>/dist-dev (.env-test) + apps/<app>/dist-prod (.env-prod)
```

Chaque `build:<app>` (backend + 11 apps clientes) produit **toujours** les deux builds via `scripts/build.mjs`, sans tenir compte du `.env` actif, avec un garde-fou qui vérifie le projet Firebase de chaque bundle. `docs` et `utils` gardent un build simple dans `dist`. Détails et état des environnements : **`ENVIRONNEMENTS.md`**.

Apps disponibles : `poll`, `calendar`, `folder`, `teaser`, `facts`, `potm`, `prono`, `quiz`, `testimony`, `tinder`, `backend`, plus `docs` et `utils`. Service serveur : `api` (`npm run dev:api`, pas de build Vite).

Lint (par app, pas de script agrégé à la racine) :

```bash
npm run lint -w apps/<app>   # eslint . — présent dans toutes les apps sauf `docs`
```

Tests (`node --test`, pas de framework) uniquement sur le code partagé et le serveur :

```bash
npm run test:widget-model    # validation / documents 4 blocs / URL d'embed
npm run test:api             # contrat HTTP de l'API (store en mémoire, client OIDC factice)
```

Les apps Vite n'ont pas de suite de tests.

## Structure du dépôt

- `packages/services` (`@rms/services`) — code partagé Firebase / API / analytics. Point d'entrée `index.js` ré-exporte `firebase.js`, `api.js`, `analytics.js`. **La plupart des accès Firestore passent par ici.**
- `packages/ui` (`@rms/ui`) — package des **composants partagés à terme**. Le monorepo est né de la fusion de plusieurs repos séparés ; avec la multiplication des apps clientes, l'objectif est d'y **homogénéiser les composants communs** plutôt que de les recoder dans chaque nouvelle app. **État actuel : vide** — seul un placeholder `WelcomeUI` existe, aucun composant réel n'a encore été extrait, et aucune app cliente ne l'importe (les composants vivent toujours en double dans chaque app).
- `packages/widget-model` (`@rms/widget-model`) — **la fabrique unique des documents `widgets`**, sans dépendance Firebase (utilisable navigateur et Node) : `transformWidgetData(saveData, { serverTimestamp })` (formulaire plat → 4 blocs, tous types), `validate*` / `build*SaveData` pour les 11 formats (`toTimestamp` injecté pour les dates), `widgetFormFromDoc` / `widgetStatsOnEdit` (modification : formulaire pré-rempli, compteurs gardés par id), `buildEmbedUrl` (URL d'iframe), `WIDGET_FORMS` (description des formulaires, publiée par l'API pour le Hub). Consommée par `backend` et `api` pour qu'ils écrivent des documents identiques. Ne jamais recoder une règle ou un mapping dans un écrivain.
- `.specify/` + `specs/NNN-<nom>/` — **Spec Kit** : constitution du projet (`.specify/memory/constitution.md`) et, par fonctionnalité transverse, `spec.md` → `plan.md` (+ `research.md`, `data-model.md`, `contracts/`, `quickstart.md`) → `tasks.md`. Skills `/speckit-*` dans `.claude/skills/`.
- `legacy-redirects/` — anciens dossiers FTP `bl-tools-client-*` (cible du déploiement).
- `oembed/oembed.php` — endpoint **oEmbed** (spec oembed.com) commun à tous les widgets clients : reçoit `?url=<URL du widget>` et renvoie un JSON `type: "rich"` contenant l'iframe. Sert aux intégrations qui n'acceptent pas d'iframe brute (liveticker Tickaroo, Ring). Hôtes acceptés : prod et test (`ALLOWED_HOSTS`).
- `n8n_workflows/` — workflows externes de reporting analytique (Slack). Pas du code applicatif. Leur accès à Firestore (compte de service, rôle, remplacement de clé) : `n8n_workflows/acces_firestore.md`.

### Les apps de `/apps`

Toutes les apps sauf `api` sont des projets **Vite + React 19 indépendants**, mais elles ne jouent pas le même rôle. Bien distinguer :

- **`backend`** — l'application **« mère »** : le dashboard d'administration qui permet de **créer et éditer le contenu** consommé par les apps clientes (auth Firebase, CRUD Firestore, formulaires `Form/*.jsx`, images dans Firebase Storage). Avec `api` (création et modification des 11 formats par le Hub Rédaction), c'est le seul point d'entrée d'écriture « métier » ; les widgets clients ne font que lire ce contenu et incrémenter des compteurs.

- **`api`** — service Node (Cloud Run) d'écriture **serveur à serveur** pour le Hub Rédaction (OIDC Google + liste blanche, `Idempotency-Key`) : `POST/GET/PUT` pour les 11 formats (`/polls`, `/calendars`, `/tinders`, `/quizzes`, `/teasers`, `/folders`, `/natinotes`, `/potms`, `/facts`, `/pronos`, `/testimonies` ; images copiées dans Firebase Storage), `PATCH /polls`, `POST /images`, `GET /teams`, `GET /widget-types` (description des formulaires, `packages/widget-model/forms.js`). Écrit avec un compte de service dédié (contourne les règles Firestore et Storage, borné par l'IAM). Contrat et décisions : `specs/001-poll-create-api/` à `specs/006-hub-edit/` ; déploiement : `apps/api/README.md`. Ne lit pas le `.env` racine.

- **Apps clientes** (les widgets embarqués en iframe) : `calendar`, `facts`, `folder`, `poll`, `potm`, `prono`, `quiz`, `teaser`, `testimony`, `tinder`. Chacune rend un type de widget créé depuis le `backend`, à partir d'un document Firestore identifié par l'URL de l'iframe.

- **`utils`** — application **utilitaire jetable**, codée à la va-vite pour exécuter les tâches de **migration** (dans le cadre de la refactorisation récente `embeds` → `widgets`). Son emplacement dans `/apps` n'est pas considéré comme pertinent à terme ; elle est là temporairement. Ne pas s'en inspirer comme modèle.

- **`docs`** — **vitrine des composants partagés** (type « storybook »). C'est la seule app qui importe `@rms/ui` : sidebar listant les composants + sélecteur de marque pour tester le theming. Elle a vocation à présenter les composants qui seront **extraits des apps clientes vers `packages/ui`**. Pour l'instant elle n'affiche que le placeholder `WelcomeUI` (aucun composant partagé n'existe encore). Ce n'est pas un widget client.

⚠️ **Sous-dépôts git imbriqués** : les **11 apps** (les 10 clientes + `backend`) contiennent chacune leur propre `.git` — héritage des repos séparés d'avant le monorepo. Ce ne sont pas de simples dossiers : un `git add` à la racine ne les suit pas comme du code normal. **Vérifier dans quel repo on se trouve avant de committer.** Seules `docs`, `utils` et `api` sont de vrais dossiers du repo racine (pas de `.git` propre).

## Dépôt frère : Sidekick (Hub Rédaction)

L'extension Chrome **Sidekick** (`../chrome-romandie-extension`, GitHub `thomasbassery-sys/chrome-romandie-extension`) crée et intègre des widgets dans les articles Ring par l'**API** (`apps/api`), via le relais de son backend (`backend/src/blick-tools.js`) et l'outil Box & iframes (`src/tools/blick-tools/`). Les deux dépôts sont menés dans la même conversation ; les règles communes (annonce avant toute modification ici, accord de César avant tout déploiement, ordre des changements à cheval sur les deux dépôts) sont dans `../chrome-romandie-extension/CLAUDE.md`.

- **Toute contrainte sur un widget** (champ obligatoire, nombre d'éléments, format, marque) vit dans `packages/widget-model`, utilisé par le dashboard et l'API. Un formulaire du dashboard (`apps/backend/src/components/Form/*.jsx`) n'en ajoute jamais une de son côté : sinon un widget valide dans le dashboard ne l'est plus par l'API (cas du tinder à 3 cartes, corrigé en spec 003).
- **Un changement du contrat de l'API ou des règles du modèle** se vérifie aussi côté Sidekick : formulaires de l'extension (`src/tools/blick-tools/`), relais et ses tests (`backend/`).

### Faire évoluer un widget : où toucher quoi

Le dashboard a ses propres formulaires (`Form/*.jsx`) ; l'extension construit les siens à partir de la description publiée par l'API (`GET /widget-types`). Un changement de widget se reporte donc dans les deux, dans cet ordre :

**Règle changée** (champ obligatoire, borne, nombre d'éléments) : `validate<Type>` dans `packages/widget-model/<type>.js`, constante reprise par `forms.js`. Dashboard, API et extension suivent sans autre retouche.

**Champ ajouté, retiré ou renommé** :
1. `packages/widget-model/<type>.js` : `validate<Type>`, `build<Type>SaveData`, `<type>FormFromDoc` (relecture pour la modification) ; mapping dans `transform.js` si besoin.
2. `packages/widget-model/forms.js` : le champ dans `WIDGET_FORMS` (type de saisie, libellé, exemple, obligation).
3. `apps/api/src/widgets.js`, `FORMAT_RULES.<type>` (sondage : création dans `polls.js`) : `parse` (champs racine ; les éléments de liste passent tels quels, sauf les dates du calendrier, recopiées champ par champ), `fingerprint` (rejeu d'une même `Idempotency-Key`) et `project` (lecture `GET`).
4. Dashboard : `apps/backend/src/components/Form/<Type>Form.jsx` et l'entrée de `Form.jsx`, mêmes libellé et exemple qu'au point 2.
5. App cliente `apps/<type>/` si le lecteur voit le champ.
6. Tests : `REQUESTS` dans `packages/widget-model/test/edit.test.js`, puis `npm run test:widget-model` et `npm run test:api`. Le test « description du … conforme aux règles de l'API » remplit chaque champ décrit, crée, relit et renvoie le widget : un oubli au point 1 ou dans `parse` le fait échouer (pas dans `fingerprint` ni `project`).
7. Extension : rien pour un type de saisie déjà connu ; un `kind` nouveau se rend dans `src/tools/blick-tools/form-builder.js` (Sidekick).

**Nouveau widget** : `SPEC_TEMPLATE.md` (4 faces, dont la description, l'API et les fichiers à toucher dans Sidekick).

**Déploiement** : API et dashboard en test, puis Sidekick, recette sur Ring stage, puis production des deux côtés (accord de César à chaque déploiement).

## Modèle de données Firestore (la règle d'or)

Tout document de la collection `widgets` a **exactement 4 propriétés à la racine**, et jamais d'autres :

```json
{
  "type": "poll",          // seul champ primitif racine — pilote le composant à appliquer
  "meta":  { "id", "brand", "theme", "author", "deleted", "timeCreated", "timeUpdated", "title", "label" },
  "stats": { "views": 0, ... },  // UNIQUEMENT les compteurs (écritures atomiques des end-users)
  "data":  { ... }         // tout le métier : title, label, tableaux d'items, réglages…
}
```

Règles non négociables (voir `widget_structure_guide.md` pour le détail complet) :

- Les champs textuels globaux (`title`, `label`, `teaserTitle`…) vont dans **`data`**, jamais dans `meta`.
- Les compteurs vont **exclusivement dans `stats`**. Ne jamais les réinjecter dans `data`.
- Pour toute liste d'éléments réordonnables recevant des votes/clics (questions, réponses, cartes…), les compteurs sont **mappés par l'`id` unique de l'élément**, jamais par l'index du tableau. Les formulaires backend (`PollForm.jsx`, `FolderForm.jsx`…) doivent générer et conserver cet `id`.
- La mise à jour de widgets à compteurs alimentés par les users se fait via **`runTransaction`** (lecture des `stats` existants + merge), voir `packages/services/api.js`.

### Legacy : `embeds` → `widgets`

La collection historique s'appelait `embeds` (structure « à plat », hétérogène) ; une migration Blue/Green l'a copiée vers `widgets` (structure à 4 blocs). Le code de `packages/services/api.js` gère **encore les deux structures** (ancienne plate et nouvelle imbriquée) — d'où les fallbacks du type `stats.tinderVotes || data.tinderVotes`. Ne pas « simplifier » ces fallbacks sans vérifier qu'aucun document ancien ne subsiste.

Dans le backend (`apps/backend/src/components/Form/Form.jsx`), le pattern est un **Adaptateur** : `getLegacyEmbed` aplatit les 4 blocs pour le formulaire React, `transformWidgetData` (importé de `@rms/widget-model`, avec le `serverTimestamp` du SDK client) re-package en 4 blocs avant l'envoi Firestore. Lors d'une édition, la priorité doit aller aux données du formulaire (`formData`), pas au `legacyEmbed`. Tout nouveau mapping de champ s'ajoute dans `packages/widget-model/transform.js`, jamais dans `Form.jsx`. (`apps/utils` garde sa propre copie de migration, jetable.)

## Conventions des widgets (frontend)

> Pour **créer un nouveau widget**, partir de `SPEC_TEMPLATE.md` (racine) : il structure la spec en 3 faces indissociables — modèle Firestore 4 blocs, app cliente, formulaire backend.

- **Identification du widget** : chaque app cliente lit son document dans l'URL de l'iframe via le param **`?<type>Doc=<firestoreId>`** (`?pollDoc=abc`, `?quizDoc=xyz`, `?pronoDoc=…`). C'est le seul param universel — les 10 apps le respectent.
- ⚠️ **Le param `?brand=` n'est PAS universel** : seule `poll` le lit, et **pas pour le style**. Le branding visuel (`App brand-blick`/`brand-pme`) vient exclusivement de `meta.brand` dans Firestore. `&brand=pme` sert uniquement au script inline de `apps/poll/index.html`, qui active l'intégration de la page hôte PME (envoi de la hauteur via `postMessage`, écoute du message `dark-mode`, signal `iframe-ready`). Le backend l'ajoute à l'URL copiée (`ListItem.jsx`) à partir de `meta.brand`. Ne pas confondre avec la **couleur de marque du design system** (variables CSS `--color-fill-brand`, classes `bg-brand`) qu'utilisent `facts`, `potm`, `quiz` — celle-ci vient du CSS, pas de l'URL.
- Chargement typique : `fetchWidgetData(docId, 'widgets')` → incrément de vue via `incrementCounterViews` → event analytics via `dataLayerPush*` (poussé dans `window.blickDataLayer`).
- Anti-double-vote côté client via `localStorage` (clé `hasVoted_<docId>` etc.), désactivable par un flag `isDev` dans le composant.
- `vite.config.js` des apps clientes et du backend utilise `base: "./"` (chemins relatifs → app agnostique au dossier de déploiement) et `envDir: '../../'` (les variables d'env sont lues à la **racine du monorepo**).

### Boilerplate `index.html` (à répliquer dans toute nouvelle app cliente)

Le `<head>`/`<body>` de chaque app cliente doit contenir, en plus du montage React :

- **`<script>window.blickDataLayer = [];</script>`** en tout premier dans le `<head>` — initialise le dataLayer **avant** tout `dataLayerPush*`. Sans ça, l'analytics est silencieusement perdu.
- **`<link rel="stylesheet" href="https://utils.blick.ch/static/global/css/base.css" />`** — feuille de styles **globale chargée depuis le CDN** (pas un fichier local du repo). Fournit le socle visuel commun, dont les variantes de couleurs du darkmode.
- **`<script src="https://www.blick.ch/assets/iframeHeightAdjustment.js"></script>`** — ajuste la hauteur de l'iframe côté page hôte.

Ces trois éléments sont présents dans les 10 apps clientes actuelles. Lors de la création d'une nouvelle app, **vérifier que le dataLayer fonctionne** (init dans `index.html` + appels `dataLayerPushView(docId, 'NOM_WIDGET')` dans `App.jsx`, nom en MAJUSCULES).

### Styling : Tailwind

**Tailwind est actif dans toutes les apps** (les 10 clientes + le `backend`) et **toute nouvelle app cliente doit être stylée en Tailwind**. Partout le style est **hybride** : classes utilitaires Tailwind dans le JSX + classes SCSS custom (modules, `_variables.scss`…).

Deux setups coexistent selon l'âge de l'app :

| Setup | Apps | Comment Tailwind entre |
|---|---|---|
| **v4** (à privilégier) | `prono`, `testimony` (les plus récentes) | `@import "tailwindcss";` dans `src/tailwind.css`, importé par `main.jsx` ; plugin `@tailwindcss/vite` dans `vite.config.js` |
| **v3** (historique) | les 8 autres apps clientes + `backend` | directives `@tailwind base/components/utilities;` **dans `App.scss`** ; compilé par `postcss.config.cjs` + `tailwind.config.js` |

Setup v4 de référence (cf. `testimony`) :

- `vite.config.js` : `import tailwindcss from '@tailwindcss/vite'` + `plugins: [react(), tailwindcss()]`.
- `src/tailwind.css` : `@import "tailwindcss";` puis un bloc `@theme { … }` pour les overrides du design system (tailles de texte, breakpoints…).
- `src/main.jsx` : `import './tailwind.css';`

⚠️ **Piège** : la ligne `//import './index.css'` commentée dans les `main.jsx` des apps v3 est un **vestige trompeur** (ce `index.css` n'existe pas). Elle ne signifie **pas** que Tailwind est désactivé : dans ces apps il est injecté via `App.scss`. Pour savoir comment une app charge Tailwind, chercher les directives `@tailwind` / `@import "tailwindcss"` dans `src/`, pas l'import dans `main.jsx`.

#### Direction pour le nouveau code

- **Tailwind v4** (`tailwind.css` + plugin `@tailwindcss/vite`) — pas v3.
- **Plus de SCSS.** Le SCSS des premières apps est un héritage **abandonné**. Le complément à Tailwind se fait désormais en **CSS standard avec des variables CSS** (pas de `.scss`, pas de `_variables.scss`, pas de préprocesseur).
- Les couleurs viennent des **variables du design system** (`base.css` CDN), condition du darkmode.

### Intégrer un widget développé ailleurs

Cas de figure attendu : reprendre un widget codé hors du monorepo pour l'intégrer aux Blick Tools. En plus de le câbler sur les 3 faces habituelles (Firestore 4 blocs / app cliente / form backend) :

- **Transvaser le style vers des classes Tailwind.** Ces widgets externes arrivent typiquement avec l'essentiel de leur style dans un gros fichier CSS/SCSS ; l'objectif est de convertir ce style en classes Tailwind dans le JSX plutôt que de trimballer le CSS tel quel.
- Ne garder en CSS que ce que Tailwind n'exprime pas raisonnablement (animations complexes, sélecteurs exotiques).
- **Remplacer les couleurs en dur par les variables du design system** (celles du `base.css` CDN) — sinon le darkmode `#theme=dark` ne suivra pas.

### DataLayer / analytics

Les helpers vivent dans `packages/services/analytics.js` : `dataLayerPushView`, `dataLayerPushSeeAllClick`, `dataLayerPushLinkGlobalClick`. Ils poussent des events (`iframe_impression`, etc.) dans `window.blickDataLayer` uniquement s'il existe — d'où l'importance de l'init dans `index.html`. La vue est typiquement envoyée une fois le document chargé, en parallèle de `incrementCounterViews`.

### Darkmode

Le darkmode est **entièrement piloté par le CSS**, pas par le JS. Il suffit que l'URL de l'iframe se termine par **`#theme=dark`** et le widget passe en couleurs sombres.

- Tout vient du **`base.css` CDN** (`https://utils.blick.ch/static/global/css/base.css`) chargé dans `index.html` : il définit à la fois les variables de couleur (via des « theme toggles » CSS type `--is-light-theme` / `--is-dark-theme`) **et** la bascule déclenchée par `#theme=dark`. **Aucun code par app n'est nécessaire** — c'est pour ça que ça marche identiquement sur les 10 apps du moment que `base.css` est présent et que les styles consomment ces variables.
- **Condition côté app** : styler avec les variables de couleur du design system (celles pilotées par les toggles), pas des couleurs en dur. Un fichier local `src/styles/_utils_backup.css` reproduit ces variables à titre de référence (il n'est pas forcément importé — la source de vérité reste le `base.css` CDN).
- **Cas où du JS lit quand même le hash** : quelques apps (`potm`, `quiz`) lisent `window.location.hash.includes('theme=dark')` en JS, uniquement quand elles doivent calculer une couleur côté JS (ex. couleurs de graphes/inline impossibles à exprimer en pure CSS). Ce n'est **pas** le mécanisme de bascule, juste un complément ponctuel.
- **Variante marque `pme`** : `poll` porte en plus un mécanisme distinct pour l'intégration `pme` — écoute d'un `postMessage` `{ type: "dark-mode", isDark }` envoyé par la page parente, qui toggle une classe `.dark`. À ne reprendre que si l'intégration cible l'exige.

### Consent / RGPD

Aucun snippet de gestion du consentement (CMP, `__tcfapi`, Didomi, OneTrust…) n'est **actuellement intégré** dans les apps clientes ni leurs `index.html`. Si un besoin consent apparaît, c'est à ajouter — ne pas partir du principe qu'il existe déjà.

## Configuration & environnement

Fichiers d'env à la racine (git-ignorés), tous préfixés **`VITE_`** et lus par toutes les apps via `envDir: '../../'`. **État courant des projets et migration en cours : `ENVIRONNEMENTS.md`** (à lire avant toute opération sur un environnement).

- **`.env-test`** — base **hors prod**, appelée « dev » ou « test » : projet Ringier `widget-studio-test` (depuis le 2026-11-20). Alimente les builds `dist-dev`.
- **`.env-prod`** — base de **production** (`blick-tools-app-42a99`). Alimente les builds `dist-prod`.
- **`.env`** — copie de `.env-test` ou `.env-prod`, utilisée uniquement par les serveurs de dev (`npm run dev:<app>`) et le déploiement de l'API. Les builds l'ignorent. **Vérifier lequel est actif avant de lancer une app** (on ne veut pas écrire dans la mauvaise base).

Détails :

- `packages/services/firebase.js` initialise deux instances Firestore : `db` (config `VITE_FIREBASE_*`, = le `.env` actif) et `prodDb` (config `VITE_FIREBASE_PROD_*`, initialisée seulement si présente). Long-polling forcé (`experimentalForceLongPolling`).
- **`utils` a besoin des deux connexions en même temps** (test *et* prod) pour son rôle de migration — d'où la double instance `db` / `prodDb`. Les apps clientes et le backend, eux, ne tapent qu'une seule base à la fois (le `.env` actif).
- Auth : Firebase Auth email/password, uniquement dans le backend.
- Les règles de sécurité de production (Firestore + Storage) sont versionnées dans `firebase/prod/` : c'est la source de vérité, déployée par la CLI (section suivante).

### Administration Firebase (CLI)

`firebase-tools` est en devDependency racine ; la config vit dans `firebase/` (pas à la racine) :

- `firebase/.firebaserc` — alias `prod` (`blick-tools-app-42a99` : seul le nom affiché peut changer, l'ID est immuable) et `test` (`widget-studio-test`, projet Ringier dédié).
- `firebase/firebase.<env>.json` + `firebase/<env>/{firestore,storage}.rules` — une config par environnement. Les règles Firestore de test reprennent celles de la prod (`isMember()` : `@ringier.ch` vérifié ou liste d'uid), seule la liste des comptes change. `npm run rules:check:<env>` les vérifie contre 26 cas simulés avant tout déploiement.
- `npm run rules:pull:prod` — récupère les règles **réellement déployées** (API Firebase Rules, jeton de la config gcloud `blick-prod`). À lancer avant toute modification : `firebase deploy` remplace le ruleset entier, un fichier local périmé écraserait les retouches faites dans la console.
- `npm run rules:deploy:<env>` — déploie les règles Firestore et Storage (ajouter `-- --dry-run` pour seulement les compiler côté serveur). Storage sert au back-office (`ImageUploader.jsx`, `PortraitUploader.jsx`) ; les widgets affichent les images par leur URL de téléchargement à jeton, non filtrée par les règles.
- Comptes : tout passe sous `cesar.greppin@ringier.ch` (`firebase login` + config gcloud `blick-prod`).

## Déploiement

Stratégie FTP « in-place » : le `dist-prod/` de chaque widget est uploadé directement dans son ancien dossier FTP `bl-tools-client-<widget>`, le `dist-dev/` dans le dossier équivalent de l'environnement de test (`_sandbox/widget-studio-test/bl-tools-client-<widget>`, Studio dans `_sandbox/widget-studio-test/backend/`). Grâce à `base: "./"`, aucune redirection n'est nécessaire. Les apps ne déposent rien sur le serveur : les images du Studio vont dans Firebase Storage (l'ancien `upload.php` a été supprimé). `oembed/oembed.php` se dépose à côté des dossiers `bl-tools-client-*`, dans `bl-tools-oembed/` (prod : `https://storytelling.blick.ch/fr/__is_embed_somewhere/bl-tools-oembed/oembed.php`).
