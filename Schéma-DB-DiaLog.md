Proposition de schéma de DB DiaLog

```mermaid
  classDiagram
  class User {
     id*: uuid
     first_name: varchar(255)
     last_name: varchar(255)
     email: varchar(255)
  }

  class Organization {
     siret*: varchar(255)
     name: varchar(255)
  }

  class RegulationOrder {
    id*: uuid
    reference: varchar(255)
    name: varchar(255)
    uri: varchar(255)
    created_at: datetime
    status: enum
    geom: string
  }

  class Period {
    id*: uuid
    name: varchar(255)
    start_date: datetime
    end_date: datetime
  }

  class VehicleCharacteristics {
    id*: uuid
    type: enum
    weight: integer
    height: integer
    length: integer
    width: integer
  }

  class TrafficRegulation {
    id*: uuid
    type: enum
    critair?: varchar(255)
    direction: enum
  }

  class RegulationCondition {
    id: uuid
    negate: boolean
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
     start_time: integer
     end_time: integer
  }

  class DayWeekMonth {
     id: uuid
     applicableDay: integer
     applicableMonth: integer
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