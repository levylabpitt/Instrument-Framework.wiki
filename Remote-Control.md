## Overview

Instruments using the Instrument Framework are controlled externally by messages formatted using [JSON-RPC 2.0](https://www.jsonrpc.org/). The message contains a "method" to invoke and optional "params" needed to execute the method. For example:

```{"jsonrpc": "2.0", "method": "setMagnetField", "params": [9], "id": 1}```

An example of an instrument API is "Set Magnet.vi":

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/3a5ebf31-2a48-40e0-8750-f92618f1fda1)

The PPMS and Oxford 18T magnets use different method names, ```Set Magnet``` and ```setMagnetField```, respectively. (It is not critical that they're the same, they just have to be self-consistent within an instrument type. Making them the same would be better for general lab-wide organization.)

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/6f02668a-faf6-4eb1-adf1-4a5715fb743c)

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/784a4759-74ec-4920-8cdb-86bb1bbebbae)

Set Magnet.vi uses 4 parameters (params): ```Field (T)```, ```Rate (T/min)```, ```Axis [z,x,y]```, ```Mode [persistent, driven]```

An example JSON-RPC request:

```
{"jsonrpc":"2.0","method":"setMagnetField","params":{"Field":0,"Rate":0,"Axis":"Z","Mode":"Persistent"},"id":"ac3caf5f75f9d4ed9b1bf5cd8a3812d2"}
```

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/5cd9e11c-7c59-4eea-9a63-ebe03e9bd678)

PPMS:Set Magnet.vi combines the first 3 using a typedef cluster, and ignores ```Axis```:

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/4206d837-046b-43c7-b4e9-94267605a68b)

The subVI "Remote Client.vi" handles formatting the message and sending over the appropriate communication channel (most often [ZMQ](https://zeromq.org/) over TCP).

## JSON-RPC.lvclass
This class is used to handle formatting and parsing [JSON-RPC objects](https://www.jsonrpc.org/specification), of which there are two types: **Request ** and **Response**. There are four main methods of the JSON-RPC.lvclass:
1. Create Request
2. Parse Request (also Parse Params)
3. Create Response
4. Parse Response

## Send Message.vi

![image](https://github.com/levylabpitt/Instrument-Framework/assets/26659428/29ae3c35-c74f-4c85-9b4f-81c2dd06ada8)

Here "Command" = "Method" and "Data" = "Params"
Create Request.vi converts Command and Data into a JSON-RPC Request Object simply a text string. That string is sent using zmq_send_multi.vi.