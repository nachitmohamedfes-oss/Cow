# Note de reprise : application de rationnement (à coller dans une nouvelle discussion)

Je suis Nachit, technicien d’élevage. Je construis avec toi une application web installable (PWA) de rationnement des ruminants, inspirée d’INRAtion V5. Voici où nous en sommes. Les fichiers sont dans le dossier `rationnement-app` (je te les joins : `index.html`, `sw.js`, `manifest.webmanifest`, icônes, `README.md`).

## Ce qui est fait
- **Catégories** : vache laitière (complète), veau d’élevage (avant et après sevrage, lait et aliments d’allaitement compris), génisse laitière.
- **Écrans** : liste des rations, fenêtre « Nouveau contexte » (nom, date, catégorie, troupeau, objectifs), écran de la ration (ajout d’aliments, quantités en MB, MS ou mixte, % de la MS des fourrages, prix en DH/t, % de refus, effectif), bilan, vue synthétique, comparaison de deux solutions, calcul automatique (couvre l’énergie et les PDI, ou au moindre coût), analyses économique et stocks, analyse technique, fiche de ration à imprimer ou envoyer par WhatsApp, export et import de sauvegarde.
- **Analyse technique** (vache laitière) : équilibre, santé (acidose, seuils de la figure 15.5), énergie, azote, fibre, minéraux, matière grasse, acides aminés. Veaux et génisses : équilibre, énergie, minéraux.
- **Aliments** : 40 aliments de la table INRA 2018 lus sur images (locaux et importés), plus 4 aliments lactés, le sel et des produits minéraux créés par l’utilisateur.

## Sources et décisions
- **Vache laitière** : équations du chapitre 17 de l’INRA 2018 (énergie, PDI, calcium, phosphore, ingestion, courbe de lactation, eau). Calcium de gestation pris dans le tableau 17.3 (l’équation 17.21 ne le reproduit pas). Les PDI d’entretien incluent 0,312 × poids vif (confirmé au chapitre 7).
- **Veaux et génisses** : tableaux 4.3 et 4.4 du livre INRA 2007 (Quæ 2010), interpolés. Les PDI de ces tableaux sont ceux de l’ancien système.
- **Aliments** : INRA 2018, chapitre 25 (livre p. 521 à 612). Pour un aliment qui n’existe qu’en 2007, on garde le PDIE à la place du PDI, marqué « valeur approchée ».
- **Lait** : UFL de la poudre de lait entier (INRA 2018) ; PDI approchés (protéines × 0,9), car aucun livre ne donne les protéines digestibles du lait pour un veau.
- Les besoins en magnésium et en sodium, les coefficients d’absorption des minéraux et les prix sont saisis par l’utilisateur.

## Limites connues
- Valeurs des aliments lues sur images de tables : à contrôler.
- Le calcul automatique est simple : pas de contrainte de fibre, pas de modèle du rumen, pas d’optimiseur multicritère.
- Je n’ai pas reproduit : la colonne « A calc. » avec les lettres A et B d’INRAtion (sens inconnu), « Mix », « Accéder au PCG », « Ration moyenne », l’analyse environnementale, l’amidon des fourrages (absent des tables).
- Tout est testé dans un navigateur simulé, jamais sur un vrai téléphone.

## Prochaine étape : les taurillons
1. Besoins des taurillons : chapitre 5 du livre INRA 2007 (pages 91 à 107 du livre, tableaux de besoins par poids, gain et race) et, si possible, le chapitre sur les bovins en croissance de l’INRA 2018. Unité d’énergie : UFV.
2. Ajouter la catégorie « Taurillon viande » dans la liste, avec un contexte (poids vif, gain visé, race si nécessaire) sur le modèle des génisses.
3. Reprendre mon ancienne application taurillons (fichier `index.html`, Excel `taurillons.xlsm`) pour comparer 3 ou 4 rations.
4. Garder la même méthode : lire les tableaux dans les PDF, afficher les valeurs lues pour que je les contrôle, puis les intégrer, tester, mettre à jour `sw.js` (numéro de version) et le guide.

## Mise en ligne
GitHub Pages (dépôt avec tous les fichiers à la racine), installation depuis Chrome (« Installer l’application »), puis PWABuilder pour le Play Store (compte développeur Google Play, 25 dollars une fois). Détails dans `README.md`.
