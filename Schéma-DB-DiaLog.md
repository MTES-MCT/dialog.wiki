Proposition de schéma de DB DiaLog

```mermaid
  classDiagram
  direction RL
  class User {
     id: uuid
     first_name: string
     last_name: string
     email: string
  }

  class Organization {
     siret: $siret
     name: string
  }

  class RegulationOrder {
    id: uuid
    reference: string
    name: string
    uri: string
    created_at: datetime
    status: enum
    geom: string
  }

  class Period {
    id: uuid
    name: string
    start_date: datetime
    end_date: da1,0tetime
  }

  class VehicleCharacteristics {
    id: uuid
    type: enum
    weight: int
    height: int
    length: int
    width: int
  }

  class ZFE {
    id: uuid
    critair: string
  }

  class RoadworksRegulation {
    id: uuid
    direction: enum
  }

  class ValidityException {
     id: uuid
     geom: string
  }

  User "1,N" -- "1,N" Organization
  RegulationOrder "1,1" -- "1,N" Organization
  Period "1,1" -- "1,N" RegulationOrder : valid
  Period "0,1" -- "1,N" RegulationOrder : exception
  ZFE "1,1" -- "0,1" RegulationOrder
  VehicleCharacteristics "1,N" -- "0,N" RegulationOrder
  RoadworksRegulation "1,1" -- "0,1" RegulationOrder
  ValidityException "1,1" -- "0,1" RoadworksRegulation
  ValidityException "0,1" -- "1,1" VehicleCharacteristics
```