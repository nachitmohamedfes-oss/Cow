# Rationnement des ruminants (vache laitière, veaux, génisses, taurillons)

Application web installable (PWA) : besoins de la vache laitière (INRA 2018), des veaux et des génisses (INRA 2007), choix des aliments, calcul des quantités, coût, analyse technique et fiche de ration à imprimer.

## Les fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | toute l’application (aucun fichier externe) |
| `sw.js` | service worker : fonctionnement hors connexion |
| `manifest.webmanifest` | nom, couleurs et icônes de l’application installée |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `icon.svg` | icônes |

## 1. Mettre en ligne sur GitHub Pages

1. Crée un dépôt GitHub, par exemple `rationnement`.
2. Envoie-y tous les fichiers du dossier, à la racine du dépôt.
3. Dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`, puis enregistre.
4. Après une ou deux minutes, l’application est disponible à l’adresse indiquée par GitHub (en HTTPS, ce qui est obligatoire pour l’installation).

## 2. Installer sur le téléphone

- **Android (Chrome)** : ouvre l’adresse, menu ⋮ → « Installer l’application » (ou « Ajouter à l’écran d’accueil »).
- **iPhone (Safari)** : bouton Partager → « Sur l’écran d’accueil ».

Après la première ouverture avec Internet, l’application s’ouvre aussi sans connexion.

## 3. Mettre à jour

1. Remplace `index.html` dans le dépôt.
2. Dans `sw.js`, change le numéro de version : `const V = "rationnement-v2";` (puis v3, etc.). Sans ce changement, les téléphones peuvent garder l’ancienne version.
3. Ferme puis rouvre l’application pour récupérer la nouvelle version.

## 4. Tes données

- Les rations, les prix et les produits minéraux sont enregistrés **sur l’appareil**, dans le navigateur. Ils ne sont pas envoyés sur Internet.
- Si tu effaces les données du navigateur ou si tu changes de téléphone, ils sont perdus. Utilise donc régulièrement **Exporter** (écran « Liste des rations ») pour télécharger un fichier de sauvegarde, et **Importer** pour le recharger.

## 5. Play Store avec PWABuilder

D’après ce que je sais de PWABuilder (vérifie sur le site, l’interface peut changer) :

1. Va sur pwabuilder.com et saisis l’adresse de ton application GitHub Pages.
2. Vérifie le score (manifest, service worker, icônes : tout est prévu dans ces fichiers).
3. Choisis « Package for stores », puis Android, et suis les étapes pour obtenir le paquet.
4. Il faut un compte développeur Google Play (paiement unique de 25 dollars).

## À savoir avant de l’utiliser avec des éleveurs

- Les valeurs des aliments (INRA 2018) ont été **lues sur des images de tables** : contrôle-les avant un usage professionnel.
- Les **prix** sont à saisir en dirhams par tonne. Aucun prix n’est prérempli.
- Le **calcul automatique** est simple : il couvre l’énergie et les PDI (ou le fait au moindre coût) dans la limite de la capacité d’ingestion. Il ne remplace pas le jugement du technicien et ne reproduit pas l’optimiseur d’INRAtion.
- Les besoins en **magnésium et en sodium** sont à saisir dans le contexte : ils ne figurent pas dans les livres utilisés.
- Les coefficients d’absorption des **produits minéraux** sont à saisir à la création du produit.
- Catégories disponibles : **vache laitière**, **veau d’élevage** (avant et après sevrage), **génisse laitière**, **taurillon laitier** et **taurillon viande**. Les brebis et agneaux viendront ensuite.
- **Plan par paliers de 50 kg** (génisses et taurillons, bouton « Plan par paliers » de l’écran de la ration) : tu composes la ration au poids de départ, tu coches « À calc. » sur les aliments à ajuster (en général les concentrés), puis le plan calcule la ration de chaque palier de 50 kg jusqu’au poids final, avec la durée de chaque palier, les totaux par animal et pour le troupeau, et le coût. Les aliments non cochés suivent la capacité d’ingestion de chaque palier (case à décocher pour les garder fixes). Un ⚠ signale un palier où le poids ou le gain visé sort de la table : les besoins sont alors pris à la limite du tableau.
- **Taurillons** : besoins des tableaux 5.3 à 5.8 du livre INRA 2007 (Charolais et croisés, Limousin et Blond d’Aquitaine, précocité intermédiaire, Normand et Montbéliard, Holstein, taureau de 2 ans), en **UFV** : l’énergie des aliments est comptée en UFV pour cette catégorie. Le type choisi par défaut est Holstein pour « Taurillon laitier » et Charolais pour « Taurillon viande ».
- Pour les **veaux, les génisses et les taurillons**, les besoins viennent des tableaux 4.3 et 4.4 du livre INRA 2007, interpolés entre les lignes (les PDI y sont ceux de l’ancien système). Avant sevrage, le calcium et le phosphore sont couverts par le lait : ils ne sont pas comptés. Le lait et les aliments d’allaitement sont dans la catégorie « Lait et aliments d’allaitement » (avec le plan d’allaitement des tableaux 4.1 et 4.2) : leur énergie vient de la table INRA 2018 (poudre de lait), leurs PDI sont **approchés** (protéines × 0,9). Remplace-les par les valeurs de ton aliment d’allaitement avec « Créer un aliment d’allaitement ».
- L’analyse technique complète (santé, azote, fibre, matière grasse, acides aminés) ne concerne que la **vache laitière**. Pour les veaux, les génisses et les taurillons, seules les rubriques équilibre, énergie et minéraux sont calculées.
