# Festivals de France

Le langage métier de l'annuaire de festivals destiné à faciliter la découverte de sorties culturelles en France.

## Public

**Visiteur**:
Membre du grand public qui cherche un festival pour choisir une sortie. C'est le public prioritaire du produit.
_Éviter_ : utilisateur, client, professionnel

## Référentiel

**Festival**:
Événement culturel récurrent organisé en France, identifié indépendamment d'une année donnée. Au MVP, il dure plus d'une journée et propose au moins cinq manifestations artistiques.
_Éviter_ : événement, édition

**Édition**:
Occurrence datée d'un festival, portant notamment ses dates, son statut et sa programmation propres.
_Éviter_ : festival annuel, événement

**Prochaine édition confirmée**:
Première édition future d'un festival dont les informations essentielles ont été vérifiées. C'est l'édition mise en avant sur la fiche du festival.
_Éviter_ : prochaine édition, dates à venir

**Dates à venir**:
Statut d'un festival actif dont aucune prochaine édition n'est encore confirmée. La fiche reste publiée sans afficher de date passée comme date actuelle.
_Éviter_ : prochaine édition inconnue, dates non communiquées

**Festival actif**:
Festival dont l'activité n'est pas connue comme définitivement arrêtée. Il peut avoir une prochaine édition confirmée ou le statut « dates à venir ».
_Éviter_ : festival à jour, édition active

**Lieu d'édition**:
Commune ou site où se déroule une édition. Une édition peut avoir plusieurs lieux, mais une région principale sert à la navigation.
_Éviter_ : adresse unique, ville du festival

**Fiche en attente**:
Fiche issue du référentiel initial qui n'a pas encore été vérifiée. Elle reste interne et n'est ni visible ni indexable.
_Éviter_ : brouillon public, fiche à vérifier

## Couverture

**Annuaire national**:
Référentiel couvrant la métropole et les territoires ultramarins dès le MVP, alimenté initialement par les données du Ministère de la Culture et enrichi progressivement par vérification éditoriale.
_Éviter_ : liste exhaustive, sélection régionale

## Découverte

**Axe de découverte**:
Critère principal permettant à un visiteur de parcourir l'annuaire. Au MVP, les axes sont la catégorie, la région et la période.
_Éviter_ : filtre avancé, facette

**Thème secondaire**:
Descripteur contrôlé qui précise l'univers d'un festival au sein de sa catégorie principale. Lorsqu'il réunit au moins cinq festivals actifs et vérifiés, il devient une entrée de navigation et possède une page de liste dédiée.
_Éviter_ : catégorie secondaire, étiquette libre

## Qualité

**Signalement**:
Information transmise par un visiteur pour indiquer un problème sur une fiche existante. Il ne crée ni ne modifie directement une fiche.
_Éviter_ : contribution, édition publique

**Vérification éditoriale**:
Contrôle d'une fiche publiée à partir de la source officielle de l'organisateur. Elle a lieu au minimum une fois par an, et est renforcée pour les éditions prévues dans les trois mois.
_Éviter_ : import, contribution
