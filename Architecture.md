```mermaid
graph TD
    %% Data Sources
    Alpaca[Alpaca API]
    Twitter[Twitter/Reddit APIs]

    %% Ingestion Layer
    FinanceWorker[Finance Worker]
    SocialWorker[Social Worker]

    %% Message Queue
    RawQueue[Raw Data Queue<br/>Kafka/RabbitMQ]

    %% Processing Layer
    MLProcessor[ML Signal Processor]
    SignalQueue[Signal Queue]

    %% Storage Layer
    Redis[(Redis Cache<br/>Latest Signals)]
    Postgres[(PostgreSQL<br/>Trades/Config)]
    TimescaleDB[(TimescaleDB<br/>Time-Series)]

    %% Execution Layer
    TradeExecutor[Trade Executor]
    RiskManager[Risk Manager]

    %% Client Layer
    Dashboard[Dashboard<br/>WebSocket]


    %% Connections
    Alpaca --> |stream| FinanceWorker
    Twitter --> |stream| SocialWorker
    FinanceWorker & SocialWorker --> RawQueue
    RawQueue --> MLProcessor --> SignalQueue

    SignalQueue --> TradeExecutor & TimescaleDB & Redis

    TradeExecutor --> RiskManager --> Alpaca & Postgres

    Redis -.-> |Pub/Sub| Dashboard
    Postgres -.-> |Query| Dashboard

    Dashboard -.-> |Manual Actions| TradeExecutor

```
