Proposition de schéma de DB DiaLog

v1

```mermaid
  classDiagram
  direction RL
  class User {
     id: uuid
     first_name: string
     last_name: string
     email: string
  }

  class Metropolis {
     id: uuid
     name: string
  }

  class City {
    id: uuid
    name: string
    insee_code: string
  }

  class Regulation {
    id: uuid
    reference: string
    name: string
    uri: string
    created_at: datetime
  }

  class Period {
    id: uuid
    name: string
    start_date: datetime
    end_date: datetime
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
    geom: string
  }

  class Incident {
    id: uuid
    type: enum
    geom: string
    direction: enum
    street: string
  }

  Metropolis "1,N" -- "1,1" City 
  User "1,1" -- "1,N" City
  Regulation "1,1" -- "1,N" City
  Period "1,1" -- "1,N" Regulation : valid
  Period "0,1" -- "1,N" Regulation : exception
  ZFE "1,1" -- "0,1" Regulation
  Incident "1,1" -- "0,1" Regulation
  VehicleCharacteristics "1,N" -- "0,N" Incident
```

v2

```mermaid
  classDiagram
  direction RL
  class User {
     id: uuid
     first_name: string
     last_name: string
     email: string
  }

  class Metropolis {
     id: uuid
     name: string
  }

  class City {
    id: uuid
    name: string
    insee_code: string
  }

  class RegulationOrder {
    id: uuid
    reference: string
    name: string
    uri: string
    created_at: datetime
    geom: string
  }

  class Period {
    id: uuid
    name: string
    start_date: datetime
    end_date: datetime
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
    street: string
  }

  Metropolis "1,N" -- "1,1" City 
  User "1,1" -- "1,N" City
  RegulationOrder "1,1" -- "1,N" City
  Period "1,1" -- "1,N" RegulationOrder : valid
  Period "0,1" -- "1,N" RegulationOrder : exception
  ZFE "1,1" -- "0,1" RegulationOrder
  VehicleCharacteristics "1,N" -- "0,N" RegulationOrder
  RoadworksRegulation "1,1" -- "0,1" RegulationOrder
```