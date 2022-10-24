# Spécifications des données GPS

Cette documentation permet de recenser la façon dont les différents fournisseurs ingèrent les données afin de les intégrer dans leurs propres bases de données.

## Waze

Waze se base sur le **protocole CIFS** (Closure and Incident Feed Specification) pour décrire les incidents et les routes fermées.

Les formats de données possibles peuvent être en JSON ou XML.

| Élément        | Description |
|----------------|-------------|
| id * | Identifiant alphanumérique unique (ex: LND11DEayKr)
|type *        | `ROAD_CLOSED\|ACCIDENT\|CONSTRUCTION\|HAZARD\|POLICE\|CHIT_CHAT\|JAM\|CAMERA` Uniquement le type `ROAD_CLOSED` entrainera la fermeture complète d'une route.
|subtype **         | Permet de spécifier avec plus de précision un type. [Voir la liste complète des sous-types ici](https://developers.google.com/waze/data-feed/cifs-specification#incident-subtypes).|
| polyline * | test |
| direction **| `BOTH_DIRECTIONS\|ONE_DIRECTION` Permet de spécifier si l'incident concerne un sens ou les deux. |
| street * | Indique le nom de la rue et doit correspondre à la carte Waze. |
| starttime * | Indique la date de début de l'incident. (format ISO 8601)|
| endtime **| Indique la date de fin de l'incident. Si auncune date n'est spécifiée, la valeur par défaut sera de 14 jours. (format ISO 8601)|
| lane impact | test |
| schedule | test |

**\* champs obligatoires**

**\*\* champs demandés**

Pour plus d'informations, se référer à la [documentation](https://developers.google.com/waze/data-feed/cifs-specification).

## Google Maps

## Apple Maps

## TomTom

