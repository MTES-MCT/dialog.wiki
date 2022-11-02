Proposition de schéma de DB DiaLog

La modélisation se veut compatible avec [DATEX II](https://docs.datex2.eu/).

([Modifier avec Mermaid Live Editor](https://mermaid.live/edit))

```mermaid
classDiagram
direction TB

class User {
    id*: uuid
}

class Organization {
    siret*: char[14]
    name: varchar[255]
}

class RegulationOrderRecord {
    id*: uuid
    created_at: datetime
}

class RegulationOrder {
    id*: uuid
    description: text
    issuing_authority: varchar[255]
    regulation_id: varchar[255]
    status: enum
    location?: geometry
}

class TrafficRegulation {
    id*: uuid
    type: enum
}

class RegulationCondition {
    id*: uuid
    negate?: boolean
}

class ValidityCondition {
    id*: uuid
}

class VehicleCondition {
    id*: uuid
}

class VehicleCharacteristics {
    id*: uuid
    type: enum
    max_weight_t?: float
    max_height_m?: float
    max_length_m?: float
    max_width_m?: float
    vehicle_usage?: enum
    critair?: tinyint
}
%% DATEX II: VehicleCharacteristics.critair := Emissions.emissionClassificationOther

class LocationCondition {
    id*: uuid
    location: geometry
}

class ConditionSet {
    id*: uuid
    operator: enum["and", "or", "xor"]
}

class Period {
    id*: uuid
    name: varchar[255]
    start_date: datetime
    end_date?: datetime
}

class SpecificDay {
    id*: uuid
    type: enum
}

class TimePeriodOfDay {
    id*: uuid
    start_time: integer
    end_time: integer
}

class DayWeekMonth {
    id*: uuid
    applicable_day: integer
    applicable_month: integer
}

User "1..N" <--> "1..N" Organization
Organization "1..N" <-- "1" RegulationOrderRecord
RegulationOrderRecord "1" <-- "1" RegulationOrder
RegulationOrder "0..1" <-- "1" Period : validity_by_order
RegulationOrder "1..N" <-- "1" TrafficRegulation : regulations
TrafficRegulation "0..1" <-- "1" RegulationCondition : condition
RegulationCondition "0..1" <-- "1" ConditionSet : condition_set
RegulationCondition "0..1" --> "1..N" ConditionSet : conditions
RegulationCondition "0..1" <-- "1" VehicleCondition : vehicle_condition
VehicleCondition "1" <-- "1" VehicleCharacteristics : vehicle_characteristics
RegulationCondition "0..1" <-- "1" ValidityCondition : validity_condition
ValidityCondition "1" <-- "1" Period : validity_by_order
RegulationCondition "0..1" <-- "1" LocationCondition : location_condition
Period "0..1" <-- "1" DayWeekMonth
Period "0..1" <-- "1" TimePeriodOfDay
Period "0..1" <-- "1" SpecificDay
```

<details>
<summary>Voir l'ancienne version</summary>

```mermaid
classDiagram

class User {
    id*: uuid
}

class Organization {
    siret*: char[14]
    name: varchar[255]
}

class RegulationOrder {
    id*: uuid
    reference: varchar[255]
    name: varchar[255]
    uri: varchar[255]
    created_at: datetime
    status: enum
    geom: string
}

class Period {
    id*: uuid
    name: varchar[255]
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
    critair?: tinyint
    direction: enum
}

class RegulationCondition {
    id*: uuid
    negate: boolean
    geom?: string
}

class SpecificDay {
    id*: uuid
    type: enum
}

class TimePeriodOfDay {
    id*: uuid
    start_time: integer
    end_time: integer
}

class DayWeekMonth {
    id*: uuid
    applicableDay: integer
    applicableMonth: integer
}

User "1,N" -- "1,N" Organization
Organization "1,N" -- "1,1" RegulationOrder
RegulationOrder "0,N" -- "1,1" Period
RegulationOrder "1,N" -- "1,1" TrafficRegulation 
TrafficRegulation "0,N" -- "1,1" RegulationCondition
RegulationCondition "0,1" -- "1,1" VehicleCharacteristics
RegulationCondition "0,1" -- "0,1" Period
Period "0,1" -- "1,1" DayWeekMonth
Period "0,1" -- "1,1" TimePeriodOfDay
Period "0,1" -- "1,1" SpecificDay
```

</details>