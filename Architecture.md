```mermaid
graph TD
    %% Data Sources
    Alpaca[Alpaca API]
    Twitter[Social Media/News APIs]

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
    subgraph ExecutionService[Execution Service]
        TradeExecutor[Trade Executor]
        RiskManager[Risk Manager]
    end

    %% Client Layer
    Dashboard[Dashboard<br/>WebSocket]

    %% API Gateway
    APIGateway

    %% Connections
    Twitter --> |stream| SocialWorker
    Alpaca --> |stream| FinanceWorker

    SocialWorker & FinanceWorker --> RawQueue
    RawQueue --> MLProcessor --> SignalQueue

    SignalQueue --> RiskManager & TimescaleDB & Redis

    RiskManager --> TradeExecutor --> Alpaca & Postgres

    Redis -.-> |Pub/Sub| APIGateway
    Postgres -.-> |Query| APIGateway

    APIGateway -.-> |Pub/Sub| Dashboard

    Dashboard -.-> |Manual Actions| APIGateway -.-> TradeExecutor
```
