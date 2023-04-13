```
____________                ______            _________
___  __/__(_)______ ___________  /__________________  /
__  /  __  /__  __ `__ \  _ \_  /_  __ \_  ___/  __  / 
_  /   _  / _  / / / / /  __/  / / /_/ /  /   / /_/ /  
/_/    /_/  /_/ /_/ /_/\___//_/  \____//_/    \__,_/   
```

## Timelord

Timelord is used to obtain proof of the time required for BitcoinHD to submit new blocks. We strongly recommend that you install Timelord locally to obtain reliable data continuously.

## Architecture

Timelord will query the latest challenge and related information on the blockchain through BitcoinHD's RPC service, and will guide the time proof module that should be currently running. At the same time, it will also provide a service to use it to communicate with the mining client, and provide the obtained proof data to the mining client. When the mining client receives the time proof, it will be packaged with other data and passed through RPC Services are committed to the BitcoinHD blockchain.


