# Scientific Workspace

**Scientific Workspace** est une application scientifique locale en HTML, CSS et JavaScript. Elle propose un environnement PC-first pour importer des données, structurer un dictionnaire de variables, contrôler la qualité, réaliser des analyses et produire des rapports.

## Fonctionnalités

- Import CSV, TSV, JSON, Excel, XLS et ODS
- Grille de données virtuelle avec édition et filtres
- Dictionnaire de variables avec libellés, types, mesures, unités, bornes, rôles et notes
- Détection des valeurs manquantes et revue des anomalies
- Analyses statistiques descriptives et inférentielles
- Visualisations scientifiques exportables
- Analyse qualitative de corpus
- Rapports Word (.docx) et exports CSV/XLSX
- Projets locaux avec sauvegarde IndexedDB et archives `.sw.zip`
- Exports pseudonymisés pour les données portant un identifiant

## Utilisation

Ouvrez `scientific-workspace.html` dans un navigateur moderne.

Les projets et fichiers sont traités localement : aucune donnée n’est envoyée vers un serveur. Pour les données sensibles, utilisez les exports pseudonymisés et conservez les archives dans un emplacement sécurisé.

## Sécurité

- Politique de sécurité du contenu (CSP) intégrée
- Aucun appel réseau applicatif
- Validation des archives importées
- Sanitisation stricte des SVG importés avant prévisualisation et export
- Limite de taille des archives projets
