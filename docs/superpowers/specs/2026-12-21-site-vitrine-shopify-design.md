# Site vitrine Chérelle sur Shopify — Design

Date : 2026-12-21 · Statut : validé

## Intention

Chérelle est une boulangerie-pâtisserie artisanale (98 rue de la Paroisse, 78000 Versailles), fondée par trois
associés (Jules Dutertre, Quentin Motreff, Raphaël Le Clec'h), ouverture prévue en 2027.

On veut un **site vitrine** : le visiteur découvre les produits, le projet et les trois
associés, puis **contacte la boutique ou vient acheter sur place**. Pas de vente en ligne
pour l'instant.

Le site est construit sur **Shopify** pour que la vente en ligne / click & collect puisse
être activée plus tard sans refaire le site, et pour que l'équipe modifie produits, prix,
photos et textes elle-même depuis l'administration Shopify.

## Objectifs

- Reprendre fidèlement la maquette existante (`index.html`) : palette (sienne, terre d'ombre,
  crème, doré, pierre), polices (Nunito Sans, Poppins, Cormorant Garamond), ton et structure.
- Présenter tout le catalogue de la maquette, par catégories.
- Présenter le projet (histoire, savoir-faire) et les trois associés.
- Permettre au visiteur de **contacter** la boutique (formulaire, téléphone, e-mail, plan,
  horaires) ou de **venir sur place**.
- Tout le contenu est modifiable sans code, depuis Shopify.

## Hors périmètre (pour l'instant)

- Panier, paiement, click & collect, créneaux de retrait.
- Comptes clients.

## Anti-objectifs (ce qui serait un échec même si « ça marche »)

- Un site qui ne ressemble plus à la maquette (look « thème générique Shopify »).
- Un visiteur qui croit pouvoir commander en ligne et n'y arrive pas (boutons « Commander »
  qui mènent à un panier).
- Des textes provisoires publiés comme vrais (citation de presse, téléphone, e-mail).
- Un site lent sur mobile (images lourdes).

## Contraintes

- Aucune boutique Shopify n'existe encore : l'utilisatrice la créera (essai gratuit puis
  abonnement payant, nécessaire pour retirer le mot de passe et mettre le site en ligne).
- Cette session cloud ne peut pas joindre `*.myshopify.com` : le thème est livré via GitHub
  (intégration GitHub de Shopify) ou en fichier .zip à importer.
- Le site est en français.

## Approches considérées

1. **Thème sur mesure, construit à partir de la maquette** — *retenu.*
   Fidélité totale au design, code léger donc site rapide, sections éditables dans
   l'éditeur Shopify. On respecte la structure standard d'un thème Shopify (templates
   produit, collection, panier…) pour pouvoir activer la vente plus tard.
2. **Thème Horizon (officiel) adapté** — robuste et prêt pour la vente, mais il faudrait
   surcharger une grande partie de son style pour retrouver la maquette ; résultat moins
   fidèle et plus lourd. Reste une option si la vente en ligne devient prioritaire.
3. **Site statique hors Shopify (GitHub Pages)** — gratuit et rapide, mais pas
   d'administration pour l'équipe ; écarté puisque l'utilisatrice a choisi Shopify.

Choix : Shopify (décision de l'utilisatrice) ; approche 1 (proposition de Claude).

## Ce que voit le visiteur

**Navigation** (fixe, fond terre d'ombre) : Notre histoire · La carte · Savoir-faire ·
L'équipe · Contact · bouton « Nous rendre visite ».

**Accueil** (une longue page, comme la maquette) :
1. Bandeau d'accueil — « Artisanat & Tradition française », titre, texte, photo, badge
   « Ouverture en 2027 », boutons « Découvrir la carte » et « Nous contacter ».
2. La carte — onglets Best-sellers / Pâtisserie / Cakes & Goûter / Viennoiseries / Pain /
   Chocolat ; chaque onglet affiche les produits de la collection Shopify correspondante
   (photo, nom, étiquette, description courte, prix).
3. Notre histoire — l'aventure à trois.
4. L'équipe — les trois associés (photo, rôle, parcours).
5. Savoir-faire — les 4 étapes.
6. Citation (bloc facultatif, masqué tant qu'il n'y a pas de vraie citation).
7. Newsletter (formulaire natif Shopify).
8. Pied de page — horaires, adresse, téléphone, e-mail, Instagram.

**Page produit** : photo, description complète, tailles et prix (individuel / 4-6 /
8-10 pers. en variantes), et à la place du bouton d'achat : « Disponible en boutique » +
liens « Nous contacter » / « Itinéraire ».

**Page Contact** : formulaire natif Shopify (les messages arrivent par e-mail), téléphone,
e-mail, adresse, horaires, carte Google Maps.

**Pages légales** : mentions légales et politique de confidentialité (obligatoires).

## Contenu

- Les produits de la maquette sont importés via un **fichier CSV d'import Shopify** fourni
  avec le thème : chaque produit à plusieurs tailles devient un produit avec variantes
  « Taille ». Collections : une par catégorie + « Best-sellers ».
- Les 14 images intégrées à la maquette sont extraites et optimisées ; les produits sans
  photo ont un visuel de remplacement sobre jusqu'à l'ajout de vraies photos.
- Coordonnées réelles : 98 rue de la Paroisse, 78000 Versailles · 01 39 50 79 09.
  Les mentions « au cœur de Paris » de la maquette deviennent « à Versailles ».
- Les textes provisoires restants (citation Le Fooding, e-mail) restent modifiables et
  sont signalés dans une liste « à remplacer avant la mise en ligne ».

## Livraison

- Le thème est développé dans ce dépôt (dossiers `layout/`, `sections/`, `snippets/`,
  `templates/`, `assets/`, `config/`, `locales/`), sur la branche de travail, puis :
  - soit connecté à Shopify via GitHub,
  - soit exporté en .zip à importer dans Shopify.
- Un **aperçu statique** (pages HTML générées) est publié sur un lien privé pour valider le
  rendu avant que la boutique existe.
- Un guide pas à pas en français : créer la boutique, importer le thème et le CSV, remplir
  les coordonnées, publier.
- La maquette d'origine `index.html` est conservée.

## Laissé au constructeur

- Découpage exact en sections/blocs et réglages exposés dans l'éditeur.
- Choix du visuel de remplacement des produits sans photo.
- Vérification du thème avec Shopify Theme Check.
