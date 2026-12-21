# Site vitrine Chérelle (thème Shopify) — Plan d'implémentation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Un thème Shopify sur mesure, fidèle à la maquette `index.html`, en mode vitrine (aucun achat en ligne), avec import CSV des produits, aperçu statique et guide de mise en ligne.

**Architecture:** Un script extrait de la maquette les données (produits, textes, images) vers `data/`. Le thème Shopify (`layout/ sections/ snippets/ templates/ assets/ config/ locales/` à la racine du dépôt, pour l'intégration GitHub de Shopify) rend ces contenus via des sections éditables. Un générateur d'aperçu rend le même Liquid avec `liquidjs` et des données factices, pour valider le rendu sans boutique.

**Tech Stack:** Shopify Liquid (Online Store 2.0, templates JSON), CSS/JS natifs, Node 22 (`node:test`), `node-html-parser`, `liquidjs`, `@shopify/cli` (Theme Check), Playwright (préinstallé) pour les captures.

**Spec:** `docs/superpowers/specs/2026-12-21-site-vitrine-shopify-design.md`


> **Mise à jour 2026-12-21 — source des produits :** la liste des produits, catégories, prix et tailles vient de `data/gamme.json` (relevé du Google Sheets « Gammes, Prix et Marges », marges exclues), et non plus des cartes produits de la maquette. Les produits de la maquette absents de la gamme ne sont pas repris. Catégories : boulangerie, patisserie, viennoiserie, chocolaterie, gouter, snacking, saison (+ collection best-sellers). Grands gâteaux : uniquement « 6 personnes ». Task 1 n'extrait donc de la maquette que les textes et images ; Task 2 lit `data/gamme.json` (`variants[].size` / `variants[].price`) ; le regroupement « — Individuel / 4/6 / 8/10 » de Task 1 est abandonné.

## Global Constraints

- Langue : français, `locales/fr.default.json` est la locale par défaut.
- Palette : `--burnt-sienna #964720`, `--burnt-umber #672712`, `--cream #f2edcf`, `--golden #d1ac6b`, `--stone #a18e70`, `--white #ffffff`.
- Polices : Nunito Sans (titres), Poppins (texte), Cormorant Garamond italique (déco), via Google Fonts comme la maquette.
- Coordonnées : `98 rue de la Paroisse, 78000 Versailles` · `01 39 50 79 09` (lien `tel:+33139507909`). Horaires : « Du mardi au dimanche, de 7h à 19h30 ».
- Toute mention « au cœur de Paris » / « Neuilly » devient « à Versailles ».
- **Aucun** bouton d'ajout au panier, aucun lien vers `/cart` ou `/checkout` dans le thème. Le libellé « Commander » est remplacé par « Disponible en boutique ».
- Citation « Le Fooding Paris, 2024 » : bloc présent mais **désactivé par défaut** (`show_quote: false`).
- E-mail et Instagram : réglages de thème vides par défaut ; un élément vide n'est pas affiché.
- `index.html` d'origine conservé, non modifié.
- Theme Check sans erreur (`--fail-level error`).

## Review Focus

1. Produit sans image (≈ 20 produits) → visuel de remplacement crème avec le logo, jamais d'image cassée. Test : Task 4 `card renders placeholder without image`.
2. Collection vide ou non créée (l'utilisatrice n'a pas encore créé « Chocolat ») → l'onglet affiche « Bientôt disponible », la page ne casse pas. Test : Task 4 `empty collection shows coming-soon`.
3. Produit à variante unique vs 3 tailles → page produit affiche un prix simple ou la liste des tailles avec prix, sans sélecteur d'achat. Test : Task 5 `product sizes list`.
4. Navigation au clavier / mobile 375 px → onglets de la carte utilisables au clavier (boutons, `aria-selected`), menu mobile ouvrable. Test : Task 7 vérification Playwright 375 px.
5. Formulaire de contact soumis avec succès / erreur → message de confirmation ou d'erreur en français visible. Test : Task 6 `contact form shows posted state`.

---

## Structure des fichiers

```
package.json                     scripts: test, extract, csv, preview, check
tools/extract-maquette.mjs       index.html -> data/products.json, data/content.json, assets/*.jpg|png
tools/build-csv.mjs              data/products.json -> import/produits-shopify.csv
tools/preview/build.mjs          rend le thème avec liquidjs -> preview/*.html
tools/preview/shopify-shims.mjs  filtres/tags Shopify simulés (asset_url, image_url, money, t, form, section, render…)
tests/*.test.mjs                 tests node:test
data/                            données extraites (générées, versionnées)
import/produits-shopify.csv      import produits (généré, versionné)
import/photos/                   photos produits issues de la maquette, à téléverser à la main
layout/theme.liquid
sections/  header, hero, menu-tabs, story, team, savoir-faire, quote, newsletter, footer,
           main-product, main-collection, main-page, contact-info, main-404
snippets/  product-card, product-placeholder, icon-*
templates/ index.json, product.json, collection.json, page.json, page.contact.json, 404.json,
           cart.json, search.json, list-collections.json, password.json
config/    settings_schema.json, settings_data.json
locales/   fr.default.json, fr.default.schema.json
assets/    theme.css, theme.js, logo.png, hero.jpg, boutique.jpg, equipe-*.jpg
docs/GUIDE-MISE-EN-LIGNE.md
```

---

### Task 1: Outillage + extraction de la maquette

**Files:**
- Create: `package.json`, `.gitignore` (`node_modules/`), `tools/extract-maquette.mjs`, `tests/extract.test.mjs`
- Generate: `data/products.json`, `data/content.json`, images dans `assets/` et `import/photos/`

**Interfaces:**
- Produces: `data/products.json` = tableau de
  `{ handle: string, title: string, category: "patisserie"|"cakes"|"viennoiserie"|"pain"|"chocolat", categoryLabel: string, tag: string|null, description: string, bestSeller: boolean, image: string|null /* URL https ou chemin "import/photos/<handle>.jpg" */, variants: [{ size: "Individuel"|"4/6 personnes"|"8/10 personnes"|null, price: number /* euros */ }] }`.
  Regroupement : les cartes dont le nom finit par ` — Individuel`, ` — 4/6 personnes`, ` — 8/10 personnes` forment **un** produit (titre = partie avant ` — `). Les cartes `data-cat="bestsellers"` ne créent pas de produit : elles marquent `bestSeller: true` sur le produit de même titre (si absent ailleurs, le produit est créé avec sa catégorie `product-cat`). Doublons par titre fusionnés.
- Produces: `data/content.json` = `{ hero: {eyebrow,title,text,badge}, story: {title, paragraphs[]}, team: [{name, role, bio, image}], process: [{num,title,text}], quote: {text, source}, categories: {<cat>: {icon,title,desc}} }`.
- `handle` = titre en minuscules, sans accents, espaces → `-` (ex. `entremet-cherelle`, `pain-au-chocolat`).

- [ ] **Step 1:** `npm init` avec `"type": "module"`, devDependencies `node-html-parser`, `liquidjs`, `@shopify/cli`; scripts `test: node --test tests/`, `extract`, `csv`, `preview`, `check: shopify theme check --fail-level error`. Vérifier que `npx shopify theme check --help` fonctionne hors ligne ; sinon utiliser `@shopify/theme-check-node` via un petit script `tools/check.mjs` et le noter dans le plan.
- [ ] **Step 2: Test qui échoue** — `tests/extract.test.mjs` :
  - `groups sizes into one product` : le produit `entremet-cherelle` a 3 variantes, prix `[7.5, 38, 62]`.
  - `marks best sellers` : `croissant.bestSeller === true`, `pain-complet.bestSeller === true`.
  - `no duplicate handles` : handles uniques.
  - `content uses Versailles` : `JSON.stringify(content)` ne contient ni `Paris` (hors `Ferrandi Paris`, `Ritz Paris`, `Cheval Blanc Paris`, `Le Fooding Paris`) ni `Neuilly`.
  - `team has three founders` : noms `Jules Dutertre`, `Quentin Motreff`, `Raphaël Le Clec'h`.
- [ ] **Step 3:** Lancer `npm test` → FAIL (module absent).
- [ ] **Step 4:** Implémenter `extract(htmlPath: string, outDir: string): {products, content}` dans `tools/extract-maquette.mjs` (exécutable en CLI). Les data URI sont décodées et écrites : logo → `assets/logo.png`, logo pied de page → `assets/logo-footer.png`, fond hero → `assets/hero.jpg`, photo boutique → `assets/boutique.jpg`, équipe → `assets/equipe-<prenom>.jpg`, images produits → `import/photos/<handle>.<ext>`. Si une image dépasse 400 Ko, la redimensionner à 1600 px max (Playwright/Chromium canvas ou `sharp` si disponible ; noter le choix).
- [ ] **Step 5:** `npm test` → PASS ; vérifier `ls -la assets import/photos` et que le nombre de produits est cohérent (≈ 30–40).
- [ ] **Step 6:** Commit `Outillage et extraction des données de la maquette`.

### Task 2: Import CSV Shopify

**Files:** Create `tools/build-csv.mjs`, `tests/csv.test.mjs`; Generate `import/produits-shopify.csv`

**Interfaces:**
- Consumes: `data/products.json` (Task 1).
- Produces: CSV au format d'import produits Shopify. Colonnes : `Handle, Title, Body (HTML), Vendor, Product Category, Type, Tags, Published, Option1 Name, Option1 Value, Variant Price, Variant Requires Shipping, Variant Inventory Policy, Image Src, Image Position, Status`.
  `Vendor = Chérelle`, `Type = categoryLabel`, `Tags = <category>` + `, best-seller` si best-seller + `, badge:<tag>` si `tag` non nul et n'est pas une taille (ex. `badge:Signature`, `badge:Label Rouge`), `Published = TRUE`, `Status = active`, `Variant Requires Shipping = FALSE`, `Variant Inventory Policy = continue`. Une ligne par variante, champs produit uniquement sur la 1re ligne. Produit sans taille : `Option1 Name = Title`, `Option1 Value = Default Title`. `Image Src` seulement si l'image est une URL https.
- Les collections sont créées par le guide (Task 8) en collections automatiques « Balise produit = <tag> » : handles `patisserie, cakes, viennoiserie, pain, chocolat, best-sellers`.

- [ ] **Step 1: Test qui échoue** — `tests/csv.test.mjs` :
  - `one row per variant` : nombre de lignes de données = somme des variantes.
  - `price format` : `Variant Price` de `entremet-cherelle` / `8/10 personnes` = `62.00`.
  - `escapes quotes and commas` : un champ contenant `,` ou `"` est entouré de guillemets et `"` doublé ; le CSV relu par un parseur simple redonne la description d'origine.
  - `best-seller tag` : `croissant` a `Tags` contenant `best-seller`.
  - `badge tag` : `entremet-cherelle` a `badge:Signature` dans `Tags`.
  - `utf-8 with BOM` : le fichier commence par `\uFEFF` (accents corrects dans Excel).
- [ ] **Step 2:** `npm test` → FAIL.
- [ ] **Step 3:** Implémenter `toCsv(products): string` + CLI d'écriture.
- [ ] **Step 4:** `npm test` → PASS.
- [ ] **Step 5:** Commit `Génère le CSV d'import des produits`.

### Task 3: Socle du thème + aperçu

**Files:** Create `layout/theme.liquid`, `config/settings_schema.json`, `config/settings_data.json`, `locales/fr.default.json`, `locales/fr.default.schema.json`, `assets/theme.css`, `assets/theme.js`, `sections/header.liquid`, `sections/footer.liquid`, `sections/main-404.liquid`, `templates/404.json`, stubs obligatoires `templates/cart.json`, `search.json`, `list-collections.json`, `password.json` (+ sections minimales correspondantes ; `cart` affiche « Commande en ligne bientôt disponible » et un lien vers l'accueil), `tools/preview/shopify-shims.mjs`, `tools/preview/build.mjs`, `tests/preview.test.mjs`.

**Interfaces:**
- Réglages de thème (`settings.*`) : `address` (défaut `98 rue de la Paroisse, 78000 Versailles`), `phone` (défaut `01 39 50 79 09`), `email` (vide), `instagram` (vide), `hours` (défaut `Du mardi au dimanche, de 7h à 19h30`), `maps_query` (défaut = adresse), couleurs de la palette (type `color`), `logo` (`image_picker`, repli `logo.png`).
- CSS : `assets/theme.css` reprend le CSS de la maquette, variables `:root` identiques ; les couleurs sont injectées depuis `settings` dans `theme.liquid`.
- Aperçu : `buildPreview({ themeDir, data, outDir }): Promise<string[]>` rend `templates/*.json` → `preview/index.html`, `preview/produits/<handle>.html`, `preview/collections/<handle>.html`, `preview/contact.html`, `preview/404.html`, et copie `assets/`. Shims : filtres `asset_url`, `image_url`, `image_tag`, `money` (format `7,50 €`), `t` (lit `locales/fr.default.json`), `stylesheet_tag`, `script_tag`, `escape`, `handleize`; tags `section`, `sections`, `render`, `schema` (ignoré), `form` (rend un `<form>`), `style`, `javascript`/`stylesheet` (ignorés). Objets factices : `shop`, `settings` (depuis `settings_schema` défauts + `settings_data`), `collections` (depuis tags produits), `product`, `routes`.
- Menu : liens d'ancre `/#histoire`, `/#carte`, `/#savoir-faire`, `/#equipe`, `/pages/contact`; bouton « Nous rendre visite » → `/pages/contact`.

- [ ] **Step 1: Test qui échoue** — `tests/preview.test.mjs` :
  - `renders 404 with header and footer` : `preview/404.html` contient `98 rue de la Paroisse` et `href="tel:+33139507909"`.
  - `empty email is hidden` : aucun `mailto:` quand `settings.email` est vide.
  - `no cart links` : aucun fichier de `preview/` ne contient `/cart` (hors page cart elle-même) ni `/checkout`.
- [ ] **Step 2:** `npm test` → FAIL.
- [ ] **Step 3:** Implémenter le socle et le générateur d'aperçu.
- [ ] **Step 4:** `npm test` → PASS ; `npm run check` → 0 erreur.
- [ ] **Step 5:** Commit `Socle du thème et générateur d'aperçu`.

### Task 4: Page d'accueil

**Files:** Create `sections/hero.liquid`, `menu-tabs.liquid`, `story.liquid`, `team.liquid`, `savoir-faire.liquid`, `quote.liquid`, `newsletter.liquid`, `snippets/product-card.liquid`, `snippets/product-placeholder.liquid`, `templates/index.json`; Modify `assets/theme.css`, `assets/theme.js`, `tests/preview.test.mjs`.

**Interfaces:**
- `index.json` ordonne : `hero, menu-tabs, story, team, savoir-faire, quote, newsletter`, contenus par défaut = `data/content.json` (textes transposés à Versailles).
- `menu-tabs` : blocs `tab` (réglages `collection`, `icon`, `title`, `description`, `limit` défaut 24). 1er onglet = `best-sellers`. Onglets = `<button role="tab" aria-selected>`; `theme.js` bascule les panneaux, clavier ←/→.
- `render 'product-card', product: p` : image (ou `product-placeholder`), étiquette = texte après `badge:` du premier tag qui commence par `badge:` (rien sinon), catégorie (`product.type`), titre, description tronquée à 140 caractères, prix (`product.price_min | money` ; préfixe « à partir de » si `price_varies`), lien vers `product.url`. Aucun bouton d'achat.
- `team` : blocs `member` (`image`, `name`, `role`, `bio`), défauts = les 3 associés et `assets/equipe-*.jpg`.
- `quote` : réglage `show_quote` défaut `false`.
- `newsletter` : `{% form 'customer' %}` avec `contact[tags]=newsletter`, message de succès « Merci, vous êtes inscrit·e ! ».

- [ ] **Step 1: Tests qui échouent** (ajoutés à `tests/preview.test.mjs`) :
  - `home has all sections` : `preview/index.html` contient les ids `histoire`, `carte`, `equipe`, `savoir-faire` et les 3 noms des associés.
  - `card renders placeholder without image` : la carte d'un produit sans image contient `class="product-placeholder"` et aucun `<img src="">`.
  - `empty collection shows coming-soon` : avec une collection `chocolat` vide dans les données factices, le panneau contient « Bientôt disponible ».
  - `quote hidden by default` : `Le Fooding` absent de `preview/index.html`.
  - `no Commander label` : le mot `Commander` absent de tout `preview/`.
- [ ] **Step 2:** `npm test` → FAIL.
- [ ] **Step 3:** Implémenter.
- [ ] **Step 4:** `npm test` → PASS ; `npm run check` → 0 erreur.
- [ ] **Step 5:** Capture Playwright 1440 px de `preview/index.html` (deviceScaleFactor 1) comparée visuellement à `index.html` : même palette, mêmes polices, même ordre de sections.
- [ ] **Step 6:** Commit `Page d'accueil`.

### Task 5: Page produit et page collection

**Files:** Create `sections/main-product.liquid`, `sections/main-collection.liquid`, `templates/product.json`, `templates/collection.json`; Modify `assets/theme.css`, `tests/preview.test.mjs`.

**Interfaces:**
- Page produit : fil d'Ariane (Accueil › catégorie), image (ou placeholder), titre, type, description complète, puis :
  - une variante : prix ;
  - plusieurs : liste `<ul class="product-sizes">` « Individuel — 7,50 € » etc.
  - encart « Disponible en boutique » + adresse + horaires + boutons « Nous contacter » (`/pages/contact`) et « Itinéraire » (`https://www.google.com/maps/search/?api=1&query=` + `settings.maps_query | url_encode`).
- Page collection : en-tête (titre, description), grille de `product-card`, pagination 24.

- [ ] **Step 1: Tests qui échouent** :
  - `product sizes list` : `preview/produits/entremet-cherelle.html` contient 3 `<li>` avec `7,50 €`, `38,00 €`, `62,00 €` ; `preview/produits/croissant.html` n'a pas de `product-sizes` et contient `1,80 €`.
  - `product has visit cta` : contient « Disponible en boutique » et un lien `google.com/maps`.
  - `collection lists its products` : `preview/collections/pain.html` contient `Pain Complet`.
- [ ] **Step 2:** FAIL. **Step 3:** Implémenter. **Step 4:** PASS + `npm run check`.
- [ ] **Step 5:** Commit `Pages produit et collection`.

### Task 6: Pages Contact et pages de contenu

**Files:** Create `sections/main-page.liquid`, `sections/contact-info.liquid`, `templates/page.json`, `templates/page.contact.json`; Modify `tests/preview.test.mjs`.

**Interfaces:**
- `page.contact.json` : `contact-info` (adresse, téléphone cliquable, e-mail si renseigné, horaires, carte Google Maps en `<iframe loading="lazy">` vers `https://www.google.com/maps?q=<maps_query>&output=embed`) + `{% form 'contact' %}` (nom, e-mail, téléphone facultatif, message).
  États : `form.posted_successfully?` → « Merci ! Votre message a bien été envoyé, nous vous répondons rapidement. » ; `form.errors` → liste des erreurs en français.
- `page.json` générique (mentions légales, confidentialité) : titre + `page.content`.
- `docs/GUIDE-MISE-EN-LIGNE.md` (Task 8) fournit les textes à coller pour les mentions légales (gabarit à compléter : raison sociale, SIRET, hébergeur Shopify).

- [ ] **Step 1: Tests qui échouent** :
  - `contact page has form and map` : `preview/contact.html` contient `<form`, `name="contact[body]"`, `output=embed`, `tel:+33139507909`.
  - `contact form shows posted state` : aperçu rendu avec `form.posted_successfully? = true` contient « Merci ! Votre message a bien été envoyé ».
- [ ] **Step 2:** FAIL. **Step 3:** Implémenter. **Step 4:** PASS + `npm run check`.
- [ ] **Step 5:** Commit `Page contact et pages de contenu`.

### Task 7: Responsive, accessibilité, performance

**Files:** Modify `assets/theme.css`, `assets/theme.js`, sections au besoin; Create `tools/preview/screens.mjs`.

**Interfaces:** `screens.mjs` produit `preview/_captures/{accueil,produit,contact}-{375,768,1440}.png` (deviceScaleFactor 1).

- [ ] **Step 1:** `screens.mjs` + vérifications Playwright à 375 px : pas de défilement horizontal (`scrollWidth <= innerWidth`), menu mobile s'ouvre (bouton `aria-expanded`), onglets de la carte activables au clavier (Tab puis →), toutes les `<img>` ont un `alt`, images hors écran en `loading="lazy"`.
- [ ] **Step 2:** Corriger jusqu'à ce que toutes les vérifications passent ; regarder les 9 captures.
- [ ] **Step 3:** `npm test` + `npm run check` → OK. Commit `Responsive et accessibilité`.

### Task 8: Livraison

**Files:** Create `docs/GUIDE-MISE-EN-LIGNE.md`, `tools/package-theme.mjs` → `dist/cherelle-theme.zip` (dossiers thème uniquement); Modify `README.md`.

- [ ] **Step 1:** Guide en français, pas à pas : créer la boutique Shopify (essai), connecter le thème via GitHub (branche) **ou** importer le .zip, importer `import/produits-shopify.csv`, téléverser les photos de `import/photos/`, créer les 6 collections automatiques par balise, créer les pages « Contact » (modèle `page.contact`), « Mentions légales », « Confidentialité », renseigner e-mail/Instagram dans Personnaliser → Paramètres du thème, liste « à remplacer avant mise en ligne » (citation, e-mail, photos Unsplash provisoires), choisir un abonnement et retirer le mot de passe, relier un nom de domaine.
- [ ] **Step 2:** `node tools/package-theme.mjs` → zip contenant `layout/ sections/ snippets/ templates/ assets/ config/ locales/` uniquement ; vérifier avec `unzip -l`.
- [ ] **Step 3:** Publier l'aperçu (`preview/`) en artefact privé ; vérifier le rendu dans l'artefact.
- [ ] **Step 4:** `npm test`, `npm run check` → OK. Commit + push `Guide de mise en ligne et paquet du thème`.
