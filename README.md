# Planning light

Version actuelle : **1.0.1** (affichée en petit dans l'en-tête et sur la page « Mes magasins »).

Planning hebdomadaire des équipes magasin, dans un seul fichier HTML (`index.html`).

- Page d'accueil « Mes magasins » : plusieurs magasins sur un même appareil
- Vues Jour, Semaine, Suivi, Équipe et Réglages
- Import du planning Pléiade en PDF (lecture des plages horaires, contrôle avec la colonne « Heures »)
- Trafic par heure importé depuis Excel ou saisi à la main, modifiable jour par jour : tranches fortes colorées et pic d'activité calé sur chaque jour
- 3e tranche horaire HNP (réunion, gestion magasin), comptée dans les heures mais déduite de la productivité
- Objectifs CA, CA N-1 et productivité (€/h, hors HNP) par jour et par semaine
- Équipe : CDI / CDD / Intérim / Alternance avec dates de contrat (contrats courts affichés uniquement sur leurs dates, contrat hebdo proratisé), repos fixe ou jours de travail fixes pour les temps partiels
- Suivi sur plusieurs semaines : compteur d'heures par collaborateur, heures planifiées vs contrats, calendrier mensuel par personne
- Planning automatique, contrôles (pauses, 10 h/jour, 11 h de repos, 48 h/semaine, repos fixe, jours de travail)
- Export PDF, Excel et code pour Power Apps (« Planning magasins »)

Les données restent enregistrées dans le navigateur de chaque appareil. Pensez à faire une sauvegarde dans un fichier depuis l'application.

## Mise en ligne

GitHub Pages : Settings › Pages › Source « Deploy from a branch » › branche `main`, dossier `/ (root)`.
