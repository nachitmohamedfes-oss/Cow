# Note de reprise : application de rationnement (à coller dans une nouvelle discussion)

Je suis Nachit, technicien d’élevage. Je construis avec toi une application web installable (PWA) de rationnement des ruminants, inspirée d’INRAtion V5. Voici où nous en sommes. Les fichiers sont dans le dossier `rationnement-app` (je te les joins : `index.html`, `sw.js`, `manifest.webmanifest`, icônes, `README.md`).

## Ce qui est fait
- **Catégories** : vache laitière (complète), veau d’élevage (avant et après sevrage, lait et aliments d’allaitement compris), génisse laitière, taurillon laitier et taurillon viande (6 types de tableaux 5.3 à 5.8, énergie en UFV).
- **Écrans** : liste des rations, fenêtre « Nouveau contexte » (nom, date, catégorie, troupeau, objectifs), écran de la ration (ajout d’aliments, quantités en MB, MS ou mixte, % de la MS des fourrages, prix en DH/t, % de refus, effectif), bilan, vue synthétique, comparaison de deux solutions, calcul automatique (couvre l’énergie et les PDI, ou au moindre coût), analyses économique et stocks, analyse technique, fiche de ration à imprimer ou envoyer par WhatsApp, **plan par paliers de 50 kg** (génisses et taurillons : durée, quantités et coût de chaque palier, totaux de la période), export et import de sauvegarde.
- **Analyse technique** (vache laitière) : équilibre, santé (acidose, seuils de la figure 15.5), énergie, azote, fibre, minéraux, matière grasse, acides aminés. Veaux, génisses et taurillons : équilibre, énergie, minéraux.
- **Aliments** : 40 aliments de la table INRA 2018 lus sur images (locaux et importés), plus 4 aliments lactés, le sel et des produits minéraux créés par l’utilisateur.

## Sources et décisions
- **Vache laitière** : équations du chapitre 17 de l’INRA 2018 (énergie, PDI, calcium, phosphore, ingestion, courbe de lactation, eau). Calcium de gestation pris dans le tableau 17.3 (l’équation 17.21 ne le reproduit pas). Les PDI d’entretien incluent 0,312 × poids vif (confirmé au chapitre 7).
- **Veaux, génisses et taurillons** : tableaux 4.3, 4.4 et 5.3 à 5.8 du livre INRA 2007 (Quæ 2010), interpolés. Les PDI de ces tableaux sont ceux de l’ancien système.
- **Aliments** : INRA 2018, chapitre 25 (livre p. 521 à 612). Pour un aliment qui n’existe qu’en 2007, on garde le PDIE à la place du PDI, marqué « valeur approchée ».
- **Lait** : UFL de la poudre de lait entier (INRA 2018) ; PDI approchés (protéines × 0,9), car aucun livre ne donne les protéines digestibles du lait pour un veau.
- Les besoins en magnésium et en sodium, les coefficients d’absorption des minéraux et les prix sont saisis par l’utilisateur.

## Limites connues
- Valeurs des aliments lues sur images de tables : à contrôler.
- Le calcul automatique est simple : pas de contrainte de fibre, pas de modèle du rumen, pas d’optimiseur multicritère.
- Je n’ai pas reproduit : la colonne « A calc. » avec les lettres A et B d’INRAtion (sens inconnu), « Mix », « Accéder au PCG », « Ration moyenne », l’analyse environnementale, l’amidon des fourrages (absent des tables).
- Tout est testé dans un navigateur simulé, jamais sur un vrai téléphone.

## Prochaine étape
1. Reprendre de mon ancienne application taurillons ce qui manque ici : la **densité énergétique visée**, la **composition de 16 concentrés** et le **CMV**, les dossiers clients avec photos et les rappels (WhatsApp, agenda).
2. Comparer 3 ou 4 rations avec mon Excel `taurillons.xlsm` pour contrôler les calculs.
3. Brebis et agneaux (tableau 6.10 et modèle AlimOVINSv5.1).
4. Garder la même méthode : lire les tableaux dans les PDF, afficher les valeurs lues pour que je les contrôle, puis intégrer, tester, mettre à jour `sw.js` (numéro de version) et le guide.

## Mise en ligne
GitHub Pages (dépôt avec tous les fichiers à la racine), installation depuis Chrome (« Installer l’application »), puis PWABuilder pour le Play Store (compte développeur Google Play, 25 dollars une fois). Détails dans `README.md`.
