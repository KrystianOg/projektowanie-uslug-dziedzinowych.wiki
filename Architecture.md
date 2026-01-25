```mermaid
graph TD
    %% Data Sources
    Alpaca[Alpaca API]
    Twitter[Social Media/News APIs]

    %% Ingestion Layer
    FinanceWorker[Finance Worker]
    SocialWorker[Social Worker]

    %% Message Queue
    RawQueue[Raw Data Queue<br/>RabbitMQ]

    %% Processing Layer
    MLProcessor[ML Signal Processor]
    SignalQueue[Signal Queue]

    %% Storage Layer
    Redis[(Redis Cache<br/>Latest Signals)]
    Postgres[(PostgreSQL<br/>Trades/Config)]
    Postgres2[(PostgreSQL<br/>Raw data)]
    %% TimescaleDB[(TimescaleDB<br/>Time-Series)]

    %% Execution Layer
    TradeExecutor[Trade Executor]
    RiskManager[Risk Manager]
    subgraph ExecutionService[Execution Service]
        TradeExecutor[Trade Executor]
        RiskManager[Risk Manager]
    end

    %% Client Layer
    Dashboard[Real-time Dashboard]

    %% API Gateway
    APIGateway

    %% Connections
    Twitter --> |stream| SocialWorker
    Alpaca --> |stream| FinanceWorker

    SocialWorker & FinanceWorker --> RawQueue
    RawQueue --> MLProcessor --> SignalQueue
    RawQueue --> Postgres2

    SignalQueue --> RiskManager & Postgres & Redis

    RiskManager --> TradeExecutor --> Alpaca & Postgres

    Redis -.-> |Pub/Sub| APIGateway
    Postgres -.-> |Query| APIGateway

    APIGateway -.-> |Pub/Sub| Dashboard

    Dashboard -.-> |Manual Actions| APIGateway -.-> TradeExecutor
```
