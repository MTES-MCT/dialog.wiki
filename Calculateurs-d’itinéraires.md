
Cette documentation permet de recenser la façon dont les calculateurs d’itinéraires ingèrent les données afin de les intégrer dans leurs propres bases de données.

# Standards et précédents

## :white_circle: GTFS

[Site web](https://gtfs.org/)

## :white_circle: DATEX II

[Site web](https://datex2.eu/) | [Documentation](https://docs.datex2.eu/)

Standard européen d'échange de données relatives au trafic routier

Page d'intérêt : [`TrafficRegulation`](https://docs.datex2.eu/trafficregulation/index.html) - Modélisation de réglementation routière, notamment émanant d'autorités compétentes

**TODO** : étudier la modélisation proposée par `TrafficRegulation`

## :white_circle:  CEREMA - Schéma sur les arrêtés permanents de circulation en ville pour le transport de marchandises

[data.gouv.fr](https://schema.data.gouv.fr/CEREMA/schema-arrete-circulation-marchandises/) | [Schéma sur GitHub](https://github.com/CEREMA/schema-arrete-circulation-marchandises) | [Espace arrêtés - Fablog (Open Data France)](https://opendatafrance.gitbook.io/fablog/espace-arretes/accueil)

Concerne seulement les arrêtés marchandises

# Services numériques

## :heavy_check_mark:  Waze

### Flux de données 
Waze se base sur le **protocole CIFS** (Closure and Incident Feed Specification) pour décrire les incidents et les routes fermées.
Le flux doit être au format **JSON** ou **XML**.

| Élément        | Description |
|----------------|-------------|
| id * | Identifiant alphanumérique unique (ex: LND11DEayKr)
|type * | `ROAD_CLOSED\|ACCIDENT\|CONSTRUCTION\|HAZARD\|POLICE\|CHIT_CHAT\|JAM\|CAMERA` Uniquement le type `ROAD_CLOSED` entrainera la fermeture complète d'une route.
|subtype | Permet de spécifier avec plus de précision un type. [Voir la liste complète des sous-types ici](https://developers.google.com/waze/data-feed/cifs-specification#incident-subtypes).|
| polyline * | Coordonnées de latitude et de longitude qui décrivent le lieu de l'incident. L'ordre des points reflète la direction de la circulation. |
| direction | `BOTH_DIRECTIONS\|ONE_DIRECTION` Permet de spécifier si l'incident concerne un sens ou les deux. |
| street * | Indique le nom de la rue et doit correspondre à la carte Waze. |
| starttime * | Indique la date de début de l'incident. (format ISO 8601)|
| endtime | Indique la date de fin de l'incident. Si auncune date n'est spécifiée, la valeur par défaut sera de 14 jours. (format ISO 8601)|
| lane impact | Permet de spécifier, dans le cas de plusieurs voies, laquelle est impactée par l'incident |
| schedule | Encapsule toutes les dates et heures de début et de fin de l'incident. |

**\* champs obligatoires**

Pour plus d'informations, se référer à la [documentation](https://developers.google.com/waze/data-feed/cifs-specification).

### Contribution

- Créer un flux partenaire : https://developers.google.com/waze/data-feed/constructing-a-partner-feed
- Configuration du flux : https://developers.google.com/waze/data-feed/feed-setup

## Google Maps

## Apple Maps

## TomTom
