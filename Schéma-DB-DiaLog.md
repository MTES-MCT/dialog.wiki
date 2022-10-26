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
    object: string
    uri: string
    create_at: datetime
  }

  class Period {
    id: uuid
    name: string
    start_date: datetime
    end_date: datetime
  }

  class Vehicle {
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
    type: string
    geom: string
    direction: enum
    street: string
  }

  User "1,1" -- "1,N" City 
  User "1,1" -- "1,N" City : être dans
  Regulation "1,1" -- "1,N" City : être dans
  Period "1,1" -- "1,N" Regulation : valid
  Period "1,1" -- "1,N" Regulation : exception
  ZFE "1,1" -- "0,1" Regulation : concerne
  Incident "1,1" -- "0,1" Regulation : appartient à
  Vehicle "1,N" -- "0,N" Incident : concerne
```