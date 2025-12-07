# -E-commerce-Customer-Behavior-Dataset
Ce classeur Excel contient une analyse complète du comportement des clients d'une plateforme e-commerce. Il permet d'explorer les tendances d'achat, les performances par localisation, et les durées de session.
📂 Structure du fichier
Feuilles de données
FeuilleDescriptionFeuil1Données brutes - Base de données complète du comportement client e-commerceFeuil2Revenue par ville Map - Analyse géographique des revenusFeuil3Performance des ventes par localisationFeuil4TCD Analyse des ventes par catégorie - Tableaux croisés dynamiquesFeuil5Performance des ventes selon le type de produitFeuil6Comparaison des durées de session
Modules VBA
Le classeur contient un module VBA (Module1) avec des macros pour le nettoyage et la standardisation des données.

🔧 Macros disponibles
1. Nettoyer_Donnees()
Efface le contenu de la feuille active tout en préservant le formatage.
Utilisation : Pour réinitialiser une feuille avant de nouvelles importations.
2. Nettoyer_Standardiser_Toutes_Feuilles()
Macro principale qui nettoie et standardise automatiquement toutes les feuilles :

Supprime les espaces superflus (début, fin, multiples)
Élimine les caractères invisibles (sauts de ligne, tabulations)
Convertit les nombres stockés en texte
Supprime les lignes et colonnes vides
Normalise le format des données

Utilisation : Exécuter avant toute analyse pour garantir la qualité des données.

🚀 Comment utiliser ce fichier
Prérequis

Microsoft Excel (2016 ou supérieur recommandé)
Macros activées (format .xlsm)

Activation des macros

Ouvrir le fichier
Cliquer sur "Activer le contenu" dans le bandeau jaune en haut
Si le bandeau n'apparaît pas : Fichier → Options → Centre de gestion → Paramètres des macros → Activer

Exécution des macros

Appuyer sur Alt + F8
Sélectionner la macro souhaitée
Cliquer sur "Exécuter"


📊 Analyses disponibles
Analyse géographique

Revenus par ville et région
Cartographie des performances commerciales
Identification des zones à fort potentiel

Analyse produits

Performance par catégorie
Ventes par type de produit
Tendances d'achat

Analyse comportementale

Durées de session des utilisateurs
Patterns de navigation
Taux de conversion


🛠️ Maintenance des données
Nettoyage régulier
Il est recommandé d'exécuter Nettoyer_Standardiser_Toutes_Feuilles() :

Après chaque import de nouvelles données
Avant de créer des rapports
En cas de problèmes de formatage

Bonnes pratiques

Toujours faire une copie de sauvegarde avant d'exécuter les macros
Vérifier les résultats après le nettoyage
Maintenir la cohérence des formats de dates et nombres


⚠️ Avertissements

Les macros modifient directement les données
Utiliser Ctrl + Z immédiatement après exécution pour annuler si nécessaire
Tester d'abord sur une copie du fichier
Ne pas exécuter Nettoyer_Donnees() sans confirmation (efface tout le contenu)


📝 Notes techniques
Format du fichier : .xlsm (Excel Macro-Enabled Workbook)
Compatibilité : Excel 2016+, Office 365
Langage : VBA (Visual Basic for Applications)
