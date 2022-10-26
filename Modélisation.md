Cette page synthétise les recherches techniques sur la modélisation existante, que ce soit pour les schémas de données standardisés ou les schémas attendus par les calculateurs d'itinéraires.

# Standards et précédents

## GTFS :white_circle: 

[Site web](https://gtfs.org/)

## DATEX II :white_circle:

[Site web](https://datex2.eu/) | [Documentation](https://docs.datex2.eu/) | [Webtool](https://webtool.datex2.eu/) | [Introduction vidéo](https://www.youtube.com/watch?v=rTUOaNRwha8)

Standard européen d'échange de données relatives au trafic routier.

Il est par exemple [utilisé par TomTom](https://developer.tomtom.com/intermediate-traffic-service/documentation/service/tomtom-traffic-incidents-intermediate-service-datex-ii#response-example) pour mettre à disposition des données d'incidents routiers, ou [par HERE](https://developer.here.com/documentation/traffic-data-service/dev_guide/index.html) pour une API "avancée" de données de trafic routier.

TODO

## CEREMA

[data.gouv.fr](https://schema.data.gouv.fr/CEREMA/schema-arrete-circulation-marchandises/) | [Schéma sur GitHub](https://github.com/CEREMA/schema-arrete-circulation-marchandises) | [Espace arrêtés - Fablog (Open Data France)](https://opendatafrance.gitbook.io/fablog/espace-arretes/accueil)

Schéma sur les arrêtés permanents de circulation en ville pour le transport de marchandises.

## Modèle de données

| Propriété | Type | Description | Obligatoire |
| -- | -- | -- | -- |
| ID | chaîne de caractères | Identifiant de l'entité (ex: 18087729-6f26-45f5-acdc-25beebf8ff2b) | Oui |
| COLL_NOM | chaîne de caractères  | Nom de la collectivité (ex: Commune d'Aix-en-Provence) | Oui |
| COLL_INSEE | chaîne de caractères | Code INSEE de la commune (ex: 13090) | Oui |
| ARR_DATE | date (format `%Y-%m-%d`) | Date de l'arrêté (ex: 2022-10-25) |Oui |
| ARR_REF | chaîne de caractères |  Référence de l'arrêté (ex: AP-13090-12) | Oui  |
| ARR_OBJET | chaîne de caractères  | Objet ou titre de l'arrêté (ex: Arrêté règlementant la circulation dans le quartier Mazarin et du palais de Justice) | Oui |
| ARR_CONSIDERANT | chaîne de caractères | Considérant de l'arrêté (ex: Considérant la dangerosité que représente le trafic des PL aux abords des groupes scolaires) | Non |
| ARR_URL | chaîne de caractères (format `uri`) | Adresse internet de l'arrêté (ex: https://carte.st-paul-les-dax.fr/wp-content/uploads/2020/06/AM-10248.pdf)| Non |
| REGL_ARTICLE | chaîne de caractères  | Article du règlement (ex: Article 4) | Non |
| REGL_SOUS_ARTICLE | chaîne de caractères  | Sous-article du règlement (ex: Sous-article 4 bis) | Non |
| REGL_CONTEXTE | chaîne de caractères | Contexte, motif, commentaire libre (ex: Forte affluence, marché)  | Non |
| REGL_MODALITE | chaîne de caractères  | Indique si l'arrêté interdit ou autorise (ex: Autorise) | Oui |
| VEH_TYPES | chaîne de caractères | Types de véhicules (`Poids lourds \| Véhicules utilitaires légers \| Vélo-cargos \| Tous véhicules`) | Non |
| VEH_TONNAGE_MODALITE | chaîne de caractères | Indication sur le tonnage minimal ou maximal (`jusqu'à \| à partir de`)| Non |
| VEH_TONNAGE | nombre réel | Tonnage du véhicule (ex: 9) | Non |
| VEH_USAGES | chaîne de caractères  | Types d'usage de véhicule (ex: Bennes à ordures ménagères) | Non |
| SAUF_VEH_USAGES | chaîne de caractères  | Exceptions sur les usages acceptés ou interdits (ex: Véhicules de livraison) | Non |
| VEH_LONG | nombre réel  | Longueur maximale exprimée en mètres (ex: 15) | Non |
| VEH_LARG | nombre réel  | Largeur maximale exprimée en mètres (ex: 3.5) | Non |
| VEH_HAUT | nombre réel  | Hauter maximale exprimée en mètres  (ex: 2) | Non |
| VEH_MOTORS | chaîne de caractères  |  Types de motorisation (ex: électrique, hydrogène, thermique) | Non |
| VEH_CQAS | chaîne de caractères | Vignettes crit'air (ex: 1\|2\|3) | Non |
| PERIODE_JH | chaîne de caractères  | Jours et heures de circulation autorisés pour la circulation exprimés selon le format [OpeningHours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours). (ex: Mo-Fr 08:00-12:00,13:00-17:30; Sa 08:00-12:00; PH off) | Non |
| PERIODE_DEBUT | chaîne de caractères | Entrée en vigueur des restrictions (ex: 'Début des vacances de la Toussaint' ou '23 Octobre') | Non |
| PERIODE_FIN | chaîne de caractères | Fin des restrictions (ex : 'Fin des vacances de la Toussaint' ou '8 Novembre') | Non |
| EMPRISE_ZONE | chaîne de caractères  | Zone associée à l'emprise (ex: Quartier du centre ville) | Non |
| EMPRISE_DESIGNATION | chaîne de caractères | Nom de la voie, ou de la zone associée. La zone peut être une aire piétonne, un quartier, une zone ZFE ([voir le schéma des ZFE](https://schema.data.gouv.fr/etalab/schema-zfe/latest.html)) (ex: Avenue Philippe Solari, Commune d'Aix-en-Provence, Quartier Mazarin, 200046977-ZFE-001) | Oui |
| EMPRISE_DEBUT | chaîne de caractères | Indication textuelle de l'endroit à partir duquel la règlementation s'applique, telle qu'écrite dans l'arrêté. Pour indiquer les coordonnées GPS, se référer au champ `GEOM_DEBUT`. (ex: 22 avenue Philippe Solari, Croisement de l'avenue Philippe Solari avec la rue Gaston de Saporta) | Non |
| EMPRISE_FIN | chaîne de caractères  | Indication textuelle de l'endroit au bout duquel la règlementation s'applique, telle qu'écrite dans l'arrêté. Pour indiquer les coordonnées GPS, se référer au champ `GEOM_FIN`. (ex: 34 bis avenue Philippe Solari, Intersection de l'avenue Philippe Solari avec le boulevard des Charmettes) | Non |
| EMPRISE_SENS | chaîne de caractères | Direction ou sens de circulation associé à la règlementation (ex: Dans le sens boulevard Maréchal Foch) | Non |
| INTERV_DUREE | heure | Durée maximale d'intervention (ex: 03:00:00) | Non |
| INTERV_HMAX | heure | Heure maximale d'intervention (ex: 22:00:00) | Non |
| GEOM_WKT | chaîne de caractères | Géométrie de la rue (ligne), ou de l'emprise (polygone) exprimée au format [WKT (Well Know Text](https://fr.wikipedia.org/wiki/Well-known_text) sous le système de projection WGS84 (EPSG:4326) (ex: LineString(5.39340184 45.56538751, 5.41017215 45.56722934, 5.42510063 45.5679079)) | Non |
| GEOM_DEBUT | point géographique  | Coordonnés GPS du début de la section (ex: 5.42101,43.53591) | Non |
| GEOM_FIN | point géographique  | Coordonnés GPS de la fin de la section (ex: 5.42101,43.53591) | Non |
| GEOM_SOURCE | chaîne de caractères | Source de la donnée depuis laquelle la donnée a été extraite (OpenStreetMap, IGN,...). (ex: BDTOPO IGN 2021) | Non |

Plus d'informations sur le [modèle de données](https://github.com/CEREMA/schema-arrete-circulation-marchandises/blob/master/documentation/schema-page.md).

# Services numériques

## Waze

### Flux de données 
Waze se base sur le **protocole CIFS** (Closure and Incident Feed Specification) pour décrire les incidents et les routes fermées.
Le flux doit être au format **JSON** ou **XML**.

| Élément        | Description | Obligatoire |
|----------------|-------------|-------------|
| id  | Identifiant alphanumérique unique (ex: LND11DEayKr) | Oui |
| type | `ROAD_CLOSED\|ACCIDENT\|CONSTRUCTION\|HAZARD\|POLICE\|CHIT_CHAT\|JAM\|CAMERA` Uniquement le type `ROAD_CLOSED` entrainera la fermeture complète d'une route. | Oui |
| subtype | Permet de spécifier avec plus de précision un type. [Voir la liste complète des sous-types ici](https://developers.google.com/waze/data-feed/cifs-specification#incident-subtypes).| Non |
| polyline | Coordonnées de latitude et de longitude qui décrivent le lieu de l'incident. L'ordre des points reflète la direction de la circulation. | Oui |
| direction | `BOTH_DIRECTIONS\|ONE_DIRECTION` Permet de spécifier si l'incident concerne un sens ou les deux. | Non |
| street | Indique le nom de la rue et doit correspondre à la carte Waze. | Oui |
| starttime | Indique la date de début de l'incident. (format ISO 8601) | Oui |
| endtime | Indique la date de fin de l'incident. Si auncune date n'est spécifiée, la valeur par défaut sera de 14 jours. (format ISO 8601) | Non |
| lane impact | Permet de spécifier, dans le cas de plusieurs voies, laquelle est impactée par l'incident | Non |
| schedule | Encapsule toutes les dates et heures de début et de fin de l'incident. | Non |

Pour plus d'informations, se référer à la [documentation](https://developers.google.com/waze/data-feed/cifs-specification).

### Contribution

- Créer un flux partenaire : https://developers.google.com/waze/data-feed/constructing-a-partner-feed
- Configuration du flux : https://developers.google.com/waze/data-feed/feed-setup

## Google Maps

## Apple Maps

## TomTom
