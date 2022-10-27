Proposition de schéma de DB DiaLog

```mermaid
  classDiagram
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

  class TrafficRegulation {
    id: uuid
    type: string
    critair?: string
    direction: enum
  }

  class RegulationCondition {
    id: uuid
    negate: bool
  }

  class Location {
     id: uuid
     geom: string
  }

  class SpecificDay {
     id: uuid
     type: enum
  }

  class TimePeriodOfDay {
     id: uuid
     start_time: int
     end_time: int
  }

  class DayWeekMonth {
     id: uuid
     applicableDay: int
     applicableMonth: int
  }

  User "1,N" -- "1,N" Organization
  RegulationOrder "1,1" -- "1,N" Organization
  Period "1,1" -- "0,N" RegulationOrder
  Period "0,1" -- "0,1" RegulationCondition
  TrafficRegulation "1,1" -- "0,1" RegulationOrder
  Location "1,1" -- "0,1" RegulationCondition
  RegulationCondition "0,1" -- "1,1" VehicleCharacteristics
  TrafficRegulation "0,n" -- "1,1" RegulationCondition
  Period "0,1" -- "1,1" DayWeekMonth
  Period "0,1" -- "1,1" TimePeriodOfDay
  Period "0,1" -- "1,1" SpecificDay
```