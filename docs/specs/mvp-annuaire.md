# MVP — Annuaire Festivals de France

## Problem Statement

Un Visiteur qui cherche un festival en France ne dispose pas d'un point d'entrée fiable réunissant une découverte par thème, région ou période et des informations réellement actuelles. Le référentiel public du Ministère de la Culture est une excellente base, mais il est fondé sur 2019 et ne peut pas être affiché comme une liste à jour sans vérification.

## Solution

Créer un annuaire national, en français, rapide et accessible. Il importe le référentiel data.gouv.fr en interne, puis publie uniquement les Festivals actifs dont l'activité et les informations essentielles ont été vérifiées auprès de l'organisateur. Chaque Festival possède une fiche pérenne qui met en avant sa Prochaine édition confirmée, ou indique clairement « dates à venir ».

Le Visiteur explore les Festivals par catégorie, thème secondaire, région et période. Les listes donnent priorité aux Prochaines éditions confirmées et renvoient vers la source officielle. Le site rend possible le Signalement d'un problème, sans offrir de contribution publique.

## User Stories

1. En tant que Visiteur, je veux comprendre immédiatement que le site recense des festivals en France, afin de savoir si le service répond à mon besoin.
2. En tant que Visiteur, je veux parcourir les Festivals par catégorie, afin de découvrir une sortie selon mes goûts culturels.
3. En tant que Visiteur, je veux parcourir les Festivals par thème secondaire, afin d'affiner ma recherche à un univers précis.
4. En tant que Visiteur, je veux consulter une page de thème seulement lorsqu'elle contient une sélection réelle, afin d'éviter des pages vides ou pauvres.
5. En tant que Visiteur, je veux parcourir les Festivals par région, afin de repérer des sorties accessibles géographiquement.
6. En tant que Visiteur, je veux parcourir les Festivals par période, afin de préparer une sortie selon mon calendrier.
7. En tant que Visiteur, je veux voir les Prochaines éditions confirmées avant les Festivals aux dates à venir, afin de privilégier les événements planifiables.
8. En tant que Visiteur, je veux consulter une fiche Festival pérenne, afin de retrouver le même festival d'une année sur l'autre.
9. En tant que Visiteur, je veux voir les dates, Lieux d'édition, catégorie, thèmes, description et lien officiel d'une Prochaine édition confirmée, afin de décider si elle me convient.
10. En tant que Visiteur, je veux voir « dates à venir » lorsqu'aucune future Édition n'est confirmée, afin de ne pas confondre une ancienne date avec une date actuelle.
11. En tant que Visiteur, je veux accéder au site de l'organisateur, afin de vérifier le programme vivant et préparer ma venue.
12. En tant que Visiteur, je veux pouvoir signaler une information erronée, afin que l'équipe puisse la vérifier sans modifier directement une fiche.
13. En tant que Visiteur sur mobile ou au clavier, je veux naviguer et lire les pages sans obstacle, afin d'accéder à l'information quel que soit mon équipement.
14. En tant que Visiteur arrivant depuis un moteur de recherche, je veux une page précisément titrée et décrite, afin de savoir ce qu'elle propose avant de l'ouvrir.
15. En tant qu'éditeur, je veux importer le référentiel du Ministère de la Culture en conservant sa version et sa date de récupération, afin de tracer l'origine des données.
16. En tant qu'éditeur, je veux distinguer les Fiches en attente des fiches vérifiées, afin qu'aucune donnée non confirmée ne soit publique ou indexée.
17. En tant qu'éditeur, je veux associer un Festival à une Édition, afin de préserver son identité tout en mettant à jour ses données annuelles.
18. En tant qu'éditeur, je veux associer une Édition à plusieurs Lieux d'édition et à une région principale, afin de couvrir les festivals multi-sites sans compliquer la navigation.
19. En tant qu'éditeur, je veux attribuer une catégorie principale et des thèmes secondaires contrôlés, afin de produire une taxonomie cohérente.
20. En tant qu'éditeur, je veux créer une page de thème à partir de cinq Festivals actifs et vérifiés, afin de garantir une utilité minimale à chaque page indexable.
21. En tant qu'éditeur, je veux vérifier une fiche au moins une fois par an et renforcer le contrôle à l'approche d'une Édition, afin de préserver la fiabilité de l'annuaire.
22. En tant qu'éditeur, je veux ajouter des informations complémentaires uniquement lorsqu'elles sont confirmées par l'organisateur, afin de ne pas induire le Visiteur en erreur.

## Implementation Decisions

- Utiliser Astro rendu côté serveur par défaut ; ne charger du JavaScript côté client que lorsque cela apporte une valeur claire.
- Modéliser séparément Festival et Édition, selon [ADR-0001](../adr/0001-festival-et-edition-distincts.md).
- Importer le jeu « Liste des festivals en France » du Ministère de la Culture sous Licence Ouverte 2.0 comme source initiale, en conservant ses métadonnées d'import.
- Faire prévaloir les sources officielles des organisateurs pour les dates, Lieux d'édition, activité et liens actuels.
- Garder les Fiches en attente hors du rendu public, du sitemap et de l'indexation.
- Prévoir les pages publiques stables de Festival, catégorie, thème, région et période. Les paramètres, résultats combinés, recherches internes et pages vides ne sont pas indexables.
- Générer les métadonnées uniques, URL canoniques, liens internes, sitemap et `robots.txt` pour les pages publiques.
- Ajouter les données structurées `Event` uniquement lorsque les dates, le lieu et l'organisateur d'une Édition sont confirmés.
- Maintenir une catégorie principale parmi la taxonomie définie, des thèmes secondaires contrôlés et une région principale par Édition.
- Afficher les contenus complémentaires (tarifs, accessibilité, public visé, réservation et image) seulement s'ils sont confirmés ; les images exigent un droit d'usage clair.
- Prévoir un formulaire ou canal de Signalement qui n'altère jamais directement les données publiées.

## Testing Decisions

- Tester le comportement rendu pour le Visiteur, et non les détails internes des composants ou du stockage.
- Utiliser des données de test représentatives : Prochaine édition confirmée, Festival actif aux Dates à venir, Fiche en attente, thème à cinq Festivals et thème sous le seuil.
- Vérifier les listes, leur ordre, le contenu de la fiche, l'absence des Fiches en attente, les métadonnées, les canoniques, l'indexabilité et les liens vers les sources officielles.
- Vérifier le rendu accessible des parcours clés au clavier et sur petit écran.
- Ajouter un contrôle de génération Astro de production. Aucun test existant ne sert de précédent dans ce dépôt initial.

## Out of Scope

- Contribution publique, modification directe de fiche par un Visiteur, avis, favoris, recherche interne et billetterie.
- Publicité, placements payants et commission.
- Copie de la programmation détaillée (artistes, séances, horaires).
- Événements d'une journée et premières éditions.
- Navigation par ville ou département, carte et filtres avancés ; ces éléments sont prévus pour la V2.
- Internationalisation, hors futur besoin explicite.

## Further Notes

- Le MVP couvre la métropole et les territoires ultramarins.
- Un Festival est récurrent, dure plus d'une journée et propose au moins cinq manifestations artistiques.
- Une fiche sans prochaine Édition confirmée reste indexable si le Festival est actif, mais affiche explicitement « dates à venir ».
- Les descriptions publiques sont uniques, factuelles et validées ; elles ne sont ni copiées ni générées à grande échelle.
- Les documents de référence sont `CONTEXT.md`, `docs/produit.md`, `docs/contenu.md` et `docs/seo.md`.
