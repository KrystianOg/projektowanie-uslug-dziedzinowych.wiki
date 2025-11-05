Actors: System, User

uc-1 user can add their alpaca credentials so the system can automatically execute trades.
> [!NOTE] 
> (User shall not forward any signals to third parties or other authorities besides them)

uc-2 user can remove their credentials and the system should stop making trades asap (and possibly close these that happened after closing)
uc-3 user can use fail-safe action (button in dashboard) - close all positions and scheduled ones as well
uc-4 user can create simple events manually from dashboard - e.g. close some positions manually
uc-5 user can view their trading history
uc-6 user can view their open positions
uc-7 user can alter configuration (TODO: think of what settings can be altered, like RISK, AMOUNT, MARKETS, PAIRS etc.)
uc-8 user can view system logs

system:
uc-1 system collects live data from alpaca api 
uc-2 system collects data from RSS feeds via pooling 
uc-3 finance & socia_media workers preprocess data and put it into the queue
uc-4 