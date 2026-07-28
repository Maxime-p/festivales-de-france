# Contenu — Festivals de France

## Source initiale

Le référentiel initial est le jeu de données du [Ministère de la Culture sur data.gouv.fr](https://www.data.gouv.fr/datasets/liste-des-festivals-en-france), publié sous **Licence Ouverte / Open Licence 2.0**.

Il sert à amorcer l'annuaire, mais ne remplace pas la vérification éditoriale des fiches. Son périmètre repose sur une année de référence 2019 : événements ayant déjà connu au moins deux éditions, se déroulant sur plus d'une journée et proposant au moins cinq spectacles, représentations, concerts ou projections.

Pour une information actuelle — dates, lieu, activité ou lien — la source officielle de l'organisateur prévaut sur le référentiel data.gouv.fr.

Conséquences :

- importer le référentiel complet en interne, sans l'exposer directement ;
- ne publier et indexer que les fiches dont l'activité et les informations essentielles sont vérifiées ;
- conserver les fiches non vérifiées en attente, hors de l'annuaire public ;
- ne pas présenter le fichier comme la liste exhaustive ou à jour des festivals ;
- vérifier séparément les dates, l'adresse, le site officiel et le statut d'activité avant publication ;
- conserver la date de récupération et la version de la ressource lors d'un import ;
- attribuer la source « Ministère de la Culture — data.gouv.fr » là où le jeu de données est réutilisé.

## Unité de publication

Une fiche représente un festival identifiable, organisé en France, avec une édition ou une programmation récurrente.

## Champs minimums

| Champ | Règle |
| --- | --- |
| Nom | Nom public du festival |
| Slug | Stable, lisible, en minuscules et sans accent |
| Description | Présente la proposition du festival, sans promesse non sourcée |
| Catégorie principale | Une seule parmi la taxonomie définie |
| Lieu | Une ou plusieurs communes ou sites ; région principale pour la navigation |
| Période | Dates précises si confirmées, sinon mois ou saison avec statut |
| Lien officiel | URL de la source organisatrice |
| Statut de vérification | `confirmé`, `à vérifier` ou `archivé` |
| Dernière vérification | Date de contrôle de la fiche |

Une fiche Festival est pérenne. Lorsqu'elle existe, la prochaine édition confirmée est affichée en priorité avec ses dates, son lieu et son lien officiel.
Lorsqu'aucune édition future n'est confirmée, la fiche affiche « dates à venir » ; une date passée n'est jamais présentée comme actuelle.
Dans les listes, les prochaines éditions confirmées sont affichées avant les festivals actifs au statut « dates à venir ».
Les tarifs, l'accessibilité, le public visé et les modalités de réservation sont facultatifs : ils ne sont affichés que lorsqu'ils sont confirmés par l'organisateur.

## Règles de rédaction

- Écrire en français clair, utile et factuel.
- Commencer par ce qui différencie le festival.
- Publier une description éditoriale unique, rédigée ou validée par l'équipe ; ne pas copier une source ni générer des textes en masse.
- Employer un ton éditorial neutre ; éviter les superlatifs et les formulations promotionnelles.
- Citer ou lier la source officielle pour les données pratiques.
- Ne pas publier de date future sans source récente. Une date passée est archivée, elle n'est pas supprimée sans raison.
- Ne pas recopier les artistes, séances ou horaires : renvoyer vers le programme vivant de l'organisateur.
- Utiliser une image uniquement lorsque son droit d'usage est explicite (organisateur, licence ou création propre) ; l'absence d'image ne bloque pas une fiche.
- Un signalement de visiteur déclenche une vérification éditoriale ; il ne modifie jamais directement une fiche.
- Vérifier chaque fiche publiée au moins une fois par an, avec un contrôle renforcé lorsqu'une édition est prévue dans les trois mois.

## Taxonomie initiale

Une fiche a une catégorie principale et peut avoir des thèmes secondaires contrôlés dès le MVP. Les thèmes secondaires sont ajoutés lorsqu'ils apportent une vraie voie de découverte. Dès qu'un thème réunit au moins cinq festivals actifs et vérifiés, il devient une entrée de navigation et possède une page de liste dédiée.

- Musique
- Cinéma
- Théâtre et arts de la scène
- Littérature
- Arts visuels
- Gastronomie
- Traditions et patrimoine

Toute nouvelle catégorie doit répondre à un besoin de navigation distinct et contenir assez de festivals pour former une page utile.
