Les jeux de données d'une [ZFE](https://schema.data.gouv.fr/etalab/schema-zfe/latest.html) doivent être au format [GeoJSON](https://fr.wikipedia.org/wiki/GeoJSON) encodé en UTF8.

Le référentiel à suivre pour la production des données est le [Référentiel Grande Echelle](https://www.data.gouv.fr/fr/datasets/referentiel-a-grande-echelle-rge/) de l'IGN. Le système de projection retenu est le [WGS 84](https://fr.wikipedia.org/wiki/WGS_84) (code EPSG 4326 en 2D) comme le recommande le standard GeoJSON. Les tronçons routiers exceptionnels doivent être extraits de la couche `TRONCON_DE_ROUTE` de la **BD Topo de l'IGN**.

# Propriétés de réglementation 

| Propriété | Type | Description | Obligatoire |
| -- | -- | -- | -- |
| id | string | Identifiant unique de l'aire réglementée (ex: 200046977-ZFE-001) | Oui |
| date_debut | date | Date d'entrée en vigueur de la réglementation (ex: 2019-07-01) | Oui |
| date_fin | date | Date de fin de la réglementation (ex: 2019-07-01) | Non |
| vp_critair | string | Véhicules particuliers : Vignette CRITAIR à partir de laquelle la circulation n'est pas autorisée (`V1\|V2\|V3\|V4\|V5\|EL\|EC`) | Oui si `vp_horaires`  |
| vp_horaires | string | Véhicules particuliers : jours et horaires de restriction au format [opening hours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours) (ex: "Mo-Fr 08:00-20:00; PH off", "24/7") | Oui si `vp_critair`  |
| vul_critair | string | Véhicules utilitaires légers : Vignette CRITAIR à partir de laquelle la circulation n'est pas autorisée (`V1\|V2\|V3\|V4\|V5\|EL\|EC`) | Oui si `vul_horaires`  |
| vul_horaires | string | Véhicules utilitaires légers : jours et horaires de restriction au format [opening hours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours) (ex: "Mo-Fr 08:00-20:00; PH off", "24/7") |  Oui si `vul_critair` |
| pl_critair | string | Poids lourds (>3,5t) : Vignette CRITAIR à partir de laquelle la circulation n'est pas autorisée (`V1\|V2\|V3\|V4\|V5\|EL\|EC`)  | Oui si `pl_horaires` |
| pl_horaires | string | Poids lourds (>3,5t) : jours et horaires de restriction au format [opening hours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours) (ex: "Mo-Fr 08:00-20:00; PH off", "24/7")  | Oui si `pl_critair` |
| autobus_autocars_critair | string | Autobus et autocars : Vignette CRITAIR à partir de laquelle la circulation n'est pas autorisée (`V1\|V2\|V3\|V4\|V5\|EL\|EC`) | Oui si `autobus_autocars_horaires` |
| autobus_autocars_horaires | string | Autobus et autocars : jours et horaires de restriction au format [opening hours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours) (ex: "Mo-Fr 08:00-20:00; PH off", "24/7") | Oui si `autobus_autocars_critair` |
| deux_rm_critair | string | Deux roues, tricycles et quadricycles à moteur : Vignette CRITAIR à partir de laquelle la circulation n'est pas autorisée (`V1\|V2\|V3\|V4\|V5\|EL\|EC`)  | Oui si `deux_rm_horaires` |
| deux_rm_horaires | string | Deux roues, tricycles et quadricycles à moteur : jours et horaires de restriction au format [opening hours d'OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:opening_hours) (ex: "Mo-Fr 08:00-20:00; PH off", "24/7")  | Oui si `deux_rm_critair` |
| url_arrete | uri | Lien de l'arrêté administratif précisant la réglementation sur la zone | Non |
| url_site_information | uri | Page web décrivant le dispositif et précisant la réglementation sur la zone ou sur le tronçon de route | Non |

Source [etalab](https://github.com/etalab/schema-zfe/blob/master/schema.json)

# Format GeoJSON

Exemple de format `polygon` :

```jsonc
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              2.408554054441555,
              48.83481394970757
            ],
            [
              2.408554054441555,
              48.83481394970757
            ],
            // ...,
          ]
        ]
      },
    }
  ]
}
```

Exemple de format `LineString`:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
       "geometry": {
           "type": "LineString",
           "coordinates": [
          [
            2.347820687176221,
            48.901125959356861,
            47.7
          ],
          [
            2.346996997726074,
            48.901107981549025,
            47.7
          ],
          [
            2.346241509012153,
            48.901090370366333,
            47.5
          ],
          [
            2.345509174938929,
            48.901075578895103,
            50.3
          ],
          [
            2.344756392565412,
            48.901059771759087,
            50.9
          ]
        ]
      }
    }]
}
```

[Voir un exemple](https://raw.githubusercontent.com/etalab/schema-zfe/master/exemple-valide-voie-speciale.geojson)