# SEO — Festivals de France

## Objectif

Obtenir un trafic organique qualifié en répondant clairement aux recherches liées aux festivals français : un festival précis, une catégorie, un lieu ou une période.

## Pages indexables

- Fiche festival : `/festivals/[slug]`
- Catégorie : `/festivals/categorie/[slug]`
- Région : `/festivals/region/[slug]`
- Département ou ville : uniquement si la page possède un contenu et une sélection suffisants.
- Période : `/festivals/mois/[mois]` lorsque le contenu est maintenu.

Les résultats de filtres combinés, pages vides, paramètres de tri et recherches internes ne sont pas indexés. Une page de thème secondaire est créée à partir de cinq festivals actifs et vérifiés, à condition qu'elle reste utile et maintenue.
Les fiches importées mais non vérifiées ne sont ni visibles ni indexables.

## Exigences par page

- Une URL canonique et stable.
- Un `title` unique qui décrit précisément la page.
- Une meta description unique et utile, sans liste artificielle de mots-clés.
- Un seul `h1`, puis une hiérarchie de titres logique.
- Du contenu éditorial propre à la page, au-delà de la seule liste.
- Des liens internes vers les fiches et taxonomies pertinentes.
- Une image avec texte alternatif descriptif lorsqu'elle apporte du sens et que son droit d'usage est explicite.

Une fiche de festival actif sans prochaine édition confirmée reste indexable, mais indique clairement « dates à venir » au lieu d'afficher une date passée.

## Données structurées

Prévoir `Event` pour les éditions dont les dates, le lieu et l'organisateur sont confirmés. Ne pas générer de balisage événementiel pour des données anciennes, incertaines ou génériques.

## Qualité technique

- HTML sémantique, compatible mobile et accessible au clavier.
- Pages rapides et rendues côté serveur par défaut.
- Sitemap et robots.txt dès que les routes publiques sont en place.
- Pas de contenu dupliqué entre les taxonomies ; chaque page doit avoir un angle éditorial propre.

## Contrôle avant publication

Vérifier l'exactitude des données, les métadonnées, l'URL canonique, les liens officiels, les liens internes et la possibilité d'indexation.
