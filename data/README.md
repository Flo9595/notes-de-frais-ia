# data

Modèle de données du mini-ERP (Google Sheets) : structure des onglets, export CSV des données de test.

## Ce que contient ce dossier

Le principe : chaque onglet a une clé, et les onglets se relient par ces clés

Salaries : clé ID_Salarie. La colonne ID_Manager pointe vers un autre salarié.
Notes : clé ID_Note. La colonne ID_Salarie dit à qui appartient la note.
Lignes : clé ID_Ligne. La colonne ID_Note rattache la dépense à sa note (une note contient plusieurs lignes), et Code_Categorie pointe vers Categories.
Validations : la colonne ID_Note dit quelle note a été validée, et ID_Valideur qui l'a validée.

## Ce que j'ai appris

_(à compléter)_
