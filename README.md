# VoltPlan

[Ouvrir VoltPlan](https://alemoine4.github.io/voltplan/) · [Voir le schéma unifilaire](https://alemoine4.github.io/voltplan/#schema) · [Télécharger VoltPlan pour une utilisation hors connexion](https://alemoine4.github.io/voltplan/VoltPlan.zip)

VoltPlan aide à préparer le tableau électrique principal d’un logement français en 230 V monophasé, avec des conducteurs en cuivre.

## Utilisation

1. Ouvrir le menu du projet et créer un projet vide ou essayer l’exemple.
2. Ajouter les pièces, les prises, les points lumineux, les volets et les appareils. En nommant une pièce, indiquer ses points lumineux et leur disjoncteur, que plusieurs pièces peuvent partager. Un « Groupe » réunit des points sans former une pièce. « Autre circuit » permet de créer un départ libre avec son nom, son calibre et sa section. « Recharge de véhicule » et « Circuit extérieur » reçoivent leur propre disjoncteur différentiel 30 mA. « Fil pilote » réunit les radiateurs d’une même zone sous un seul différentiel. Le congélateur peut avoir son propre différentiel, et le parafoudre se choisit dans les paramètres. Les différentiels sont de type A par défaut. Le réglage « Type AC quand il est admis » garde le type A pour la plaque, le lave-linge et les circuits libres.
3. Vérifier la répartition des circuits. « Ajouter une rangée » permet de l’organiser à la main. Glisser un disjoncteur vers une autre rangée, après un appui long sur écran tactile, ou utiliser « Déplacer ». À l’ajout d’un appareil, « Rangée du tableau » fixe sa place. Une alerte signale une place libre inférieure à 20 %. « Répartir automatiquement » rétablit le calcul.
4. Saisir les longueurs et puissances réelles.
5. Dans **Schéma**, sélectionner un départ pour compléter ses caractéristiques, puis télécharger le PDF ou le SVG.

Le bloc **À corriger** reste visible dans tous les onglets et dans les exports tant qu’un écart est détecté. Son absence ne vaut pas conformité.

Le signe **?** indique une donnée à préciser. Les puissances marquées d’un astérisque sont fictives.

## Installation hors connexion

Dans **Exporter**, choisir **Télécharger VoltPlan · ZIP**. Extraire l’archive, puis ouvrir le fichier `VoltPlan.html` dans un navigateur. Les calculs, le schéma et les exports fonctionnent sans connexion. Les liens vers la documentation externe nécessitent Internet.

## Transfert de projets

Les projets restent dans le stockage local du navigateur. Pour les transférer vers une autre version de l’application ou un autre appareil, sélectionner **Exporter → Sauvegarde du projet · JSON**, puis **Importer un projet JSON** depuis le menu du projet sur la version de destination. Conserver une copie avant d’effacer les données du navigateur.

## Limites

Cet outil de simulation produit un avant-projet. Les protections, les longueurs, les sections, la pose, les liaisons de terre et les contraintes particulières sont à faire vérifier par un électricien avant achat ou travaux. Le schéma de principe ne constitue pas un plan de câblage ni une attestation de conformité.

## Fichier autonome

Le fichier `index.html` réunit le code, les styles, les icônes et les polices. Aucune compilation n’est nécessaire. La licence SIL Open Font License de DM Sans est intégrée au fichier.
