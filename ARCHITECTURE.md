# Smart Parking Lot — Low-Level Architecture

## System Architecture Diagram

```mermaid
flowchart TD
    subgraph CLIENTS["🚗 Client Layer — Entry / Exit Gates"]
        ET["📷 Entry Terminal\nLicense Plate Scanner"]
        XT["🚧 Exit Terminal\nPayment & Boom Gate"]
    end

    subgraph API["🌐 REST API Layer — Spring Boot Controllers"]
        EC["EntryController\nPOST /api/v1/entry"]
        XC["ExitController\nPOST /api/v1/exit"]
    end

    subgraph SERVICE["⚙️ Service Layer — Business Logic"]
        PLS["ParkingLotService\n(Orchestrator)"]
        SAS["SpotAllocationService\n(Algorithm Engine)"]
        FCS["FeeCalculationService\n(Strategy Pattern)"]
    end

    subgraph CONCURRENCY["🔒 Concurrency Control"]
        SYNC["Java synchronized blocks\non PriorityQueues"]
        DBLOCK["DB Pessimistic Locking\nSELECT FOR UPDATE SKIP LOCKED"]
    end

    subgraph MEMORY["🧠 In-Memory Allocation State"]
        PQ1["PriorityQueue\nSmall Spots\n(Motorcycles)"]
        PQ2["PriorityQueue\nCompact Spots\n(Cars)"]
        PQ3["PriorityQueue\nLarge Spots\n(Buses)"]
    end

    subgraph REPO["🗄️ Data Access Layer — JPA Repositories"]
        VR["VehicleRepository"]
        SR["ParkingSpotRepository"]
        TR["ParkingTicketRepository"]
    end

    subgraph DB["🐘 Relational Database — PostgreSQL"]
        VT[("Vehicle\n─────────\nid UUID PK\nlicense_plate\nvehicle_type")]
        ST[("ParkingSpot\n─────────\nid UUID PK\nfloor_number\nspot_number\nspot_type\nstatus")]
        TT[("ParkingTicket\n─────────\nid UUID PK\nvehicle_id FK\nspot_id FK\nentry_time\nexit_time\nfee_calculated\nstatus")]
    end

    %% Client → API
    ET -->|"POST /api/v1/entry\n{licensePlate, vehicleType}"| EC
    XT -->|"POST /api/v1/exit\n{ticketId}"| XC

    %% API → Service
    EC --> PLS
    XC --> PLS

    %% Service orchestration
    PLS -->|"findAvailableSpot(vehicleType)"| SAS
    PLS -->|"calculateFee(ticket)"| FCS

    %% Allocation algorithm uses PriorityQueues
    SAS <-->|"synchronized pop/push"| SYNC
    SYNC --> PQ1
    SYNC --> PQ2
    SYNC --> PQ3

    %% Service → Repositories
    PLS --> VR
    PLS --> TR
    SAS --> SR

    %% Concurrency guard on DB side
    SR <-->|"atomic spot claim"| DBLOCK

    %% Repositories → DB
    VR --> VT
    SR --> ST
    TR --> TT

    %% DB Relationships
    VT -.->|"1 vehicle → many tickets"| TT
    ST -.->|"1 spot → many tickets"| TT

    %% Styling
    classDef clientStyle fill:#1e3a5f,stroke:#4a9eff,color:#fff,rx:8
    classDef apiStyle fill:#1a4731,stroke:#4caf50,color:#fff,rx:8
    classDef serviceStyle fill:#3b1f5e,stroke:#9c6fff,color:#fff,rx:8
    classDef concurrencyStyle fill:#5e3b00,stroke:#ffb347,color:#fff,rx:8
    classDef memoryStyle fill:#004d40,stroke:#26a69a,color:#fff,rx:8
    classDef repoStyle fill:#1a237e,stroke:#7986cb,color:#fff,rx:8
    classDef dbStyle fill:#37474f,stroke:#90a4ae,color:#fff,rx:8

    class ET,XT clientStyle
    class EC,XC apiStyle
    class PLS,SAS,FCS serviceStyle
    class SYNC,DBLOCK concurrencyStyle
    class PQ1,PQ2,PQ3 memoryStyle
    class VR,SR,TR repoStyle
    class VT,ST,TT dbStyle
```

---

## Data Flow — Vehicle Entry

```mermaid
sequenceDiagram
    actor Driver
    participant Gate as Entry Gate
    participant EC as EntryController
    participant PLS as ParkingLotService
    participant SAS as SpotAllocationService
    participant PQ as PriorityQueue (synchronized)
    participant DB as PostgreSQL

    Driver->>Gate: Drives up to entry
    Gate->>EC: POST /api/v1/entry {licensePlate, vehicleType}
    EC->>PLS: checkIn(licensePlate, vehicleType)
    PLS->>DB: UPSERT Vehicle (license_plate)
    PLS->>SAS: findAvailableSpot(vehicleType)
    SAS->>PQ: synchronized poll() — atomic pop
    PQ-->>SAS: ParkingSpot (floor 2, spot 14)
    SAS->>DB: UPDATE spot SET status = OCCUPIED (FOR UPDATE SKIP LOCKED)
    SAS-->>PLS: Spot assigned
    PLS->>DB: INSERT ParkingTicket (vehicle_id, spot_id, entry_time=NOW())
    PLS-->>EC: ParkingTicket (ticketId, floor, spot)
    EC-->>Gate: 200 OK — {ticketId, floor: 2, spot: 14}
    Gate-->>Driver: Boom gate opens, LED shows Floor 2 / Spot 14
```

---

## Data Flow — Vehicle Exit

```mermaid
sequenceDiagram
    actor Driver
    participant Gate as Exit Gate
    participant XC as ExitController
    participant PLS as ParkingLotService
    participant FCS as FeeCalculationService
    participant PQ as PriorityQueue (synchronized)
    participant DB as PostgreSQL

    Driver->>Gate: Scans ticket / license plate
    Gate->>XC: POST /api/v1/exit {ticketId}
    XC->>PLS: checkOut(ticketId)
    PLS->>DB: SELECT ParkingTicket WHERE id = ticketId
    DB-->>PLS: Ticket {entry_time, vehicle_type, spot_id}
    PLS->>FCS: calculate(ticket, exit_time=NOW())
    Note over FCS: HourlyFeeStrategy:<br/>hours = ceil((exit - entry) / 3600s)<br/>fee = hours × rateByVehicleType
    FCS-->>PLS: fee = $40.00
    PLS->>DB: UPDATE ParkingTicket SET exit_time, fee, status=PAID
    PLS->>DB: UPDATE ParkingSpot SET status = AVAILABLE
    PLS->>PQ: synchronized offer(spot) — push back into queue
    PLS-->>XC: {fee, duration, receiptId}
    XC-->>Gate: 200 OK — {fee: $40.00}
    Gate-->>Driver: Display fee, accept payment, open boom gate
```

---

## Class Diagram

```mermaid
classDiagram
    class Vehicle {
        +UUID id
        +String licensePlate
        +VehicleType vehicleType
    }

    class ParkingSpot {
        +UUID id
        +int floorNumber
        +int spotNumber
        +SpotType spotType
        +SpotStatus status
        +compareTo(ParkingSpot) int
    }

    class ParkingTicket {
        +UUID id
        +Vehicle vehicle
        +ParkingSpot spot
        +LocalDateTime entryTime
        +LocalDateTime exitTime
        +BigDecimal feeCalculated
        +TicketStatus status
    }

    class ParkingLotService {
        -SpotAllocationService allocationService
        -FeeCalculationService feeService
        -VehicleRepository vehicleRepo
        -ParkingTicketRepository ticketRepo
        +checkIn(licensePlate, vehicleType) ParkingTicket
        +checkOut(ticketId) ParkingTicket
    }

    class SpotAllocationService {
        -PriorityQueue smallSpots
        -PriorityQueue compactSpots
        -PriorityQueue largeSpots
        -ParkingSpotRepository spotRepo
        +findAvailableSpot(vehicleType) ParkingSpot
        +releaseSpot(spot) void
        -initQueues() void
    }

    class FeeCalculationStrategy {
        <<interface>>
        +calculate(ticket) BigDecimal
    }

    class HourlyFeeStrategy {
        -Map~VehicleType, BigDecimal~ hourlyRates
        +calculate(ticket) BigDecimal
    }

    class FeeCalculationService {
        -FeeCalculationStrategy strategy
        +calculateFee(ticket) BigDecimal
        +setStrategy(strategy) void
    }

    class VehicleType {
        <<enumeration>>
        MOTORCYCLE
        CAR
        BUS
    }

    class SpotType {
        <<enumeration>>
        SMALL
        COMPACT
        LARGE
    }

    class SpotStatus {
        <<enumeration>>
        AVAILABLE
        OCCUPIED
        MAINTENANCE
    }

    class TicketStatus {
        <<enumeration>>
        ACTIVE
        PAID
        LOST
    }

    ParkingLotService --> SpotAllocationService
    ParkingLotService --> FeeCalculationService
    ParkingLotService --> ParkingTicket
    SpotAllocationService --> ParkingSpot
    FeeCalculationService --> FeeCalculationStrategy
    HourlyFeeStrategy ..|> FeeCalculationStrategy
    ParkingTicket --> Vehicle
    ParkingTicket --> ParkingSpot
    Vehicle --> VehicleType
    ParkingSpot --> SpotType
    ParkingSpot --> SpotStatus
    ParkingTicket --> TicketStatus
```

---

## Fee Calculation Logic

| Vehicle Type | Spot Type Required | Hourly Rate | Fallback Spots |
|---|---|---|---|
| 🏍️ Motorcycle | SMALL | $10 / hr | Compact → Large |
| 🚗 Car | COMPACT | $20 / hr | Large |
| 🚌 Bus | LARGE | $30 / hr | None |

> **Rule:** Fee is charged in full hours, rounded up. Minimum charge = 1 hour.
> `fee = ceil(duration_in_seconds / 3600) × hourly_rate`

---

## Concurrency Strategy (No Redis)

```mermaid
flowchart LR
    subgraph T1["Thread 1 — Gate A"]
        A1["poll() PriorityQueue"] --> B1["DB UPDATE spot\nFOR UPDATE SKIP LOCKED"]
    end
    subgraph T2["Thread 2 — Gate B"]
        A2["poll() PriorityQueue"] --> B2["DB UPDATE spot\nFOR UPDATE SKIP LOCKED"]
    end

    PQ["synchronized\nPriorityQueue"]
    DB[("PostgreSQL")]

    A1 <-->|atomic| PQ
    A2 <-->|atomic blocked until T1 done| PQ
    B1 --> DB
    B2 --> DB

    Note["Java synchronized ensures\nonly one thread pops at a time.\nDB FOR UPDATE SKIP LOCKED\nacts as secondary safety net."]
```
