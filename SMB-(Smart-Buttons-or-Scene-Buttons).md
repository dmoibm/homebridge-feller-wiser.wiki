## Intro
WISER by Feller has wonderful scene buttons. However, these do not send any actions via the web socket. So that we can use them in Homebridge, we have to ensure that they serve the web socket interface.   
## WS Script
We can do this by assigning a job to the button that calls a Python script that passes the action via web socket.
1. Create a file, I call this ws_smb.py, an past this code to it:
```
import websockets   
import uasyncio

async def ws_task(argv):
   await websockets.Connection.push_event('/api', {'smb': {'id': argv[2], 'action': argv[0], 'type': argv[1]}})

def onButtonEvent(*argv):
    loop = uasyncio.get_event_loop()
    loop.run_until_complete(ws_task(argv))
```
2. Upload this file to the WISER µGateway 
3. Create new job by POST `{"scripts": ["ws_smb.py.py"]}` to {{WISER IP}}/api/jobs . In the result you can find the new job id.
4. Assigne this job id to the scene buttons by PATCH `{"job": {{job id}}}` to {{WISER IP}}/api/smartbuttons/{{buttonid}}
## future extentions
It would be nice if the SMBs had a status similar to the loads. This could be achieved with the following change to the script:
```
import websockets
import uasyncio

allsts = {}

async def ws_task(argv, x):
    await websockets.Connection.push_event('/api', {'smb': {'id': argv[2], 'action': argv[0], 'type': argv[1], 'allsts': x}})


def onButtonEvent(*argv):
    global allsts

    x = allsts.setdefault(argv[2], 0)
    x ^= 1
    allsts[argv[2]] = x

    loop = uasyncio.get_event_loop()
    loop.run_until_complete(ws_task(argv, x))

```
## closing remark
I'm not sure what smart buttons are. In any case, scene buttons are always smart buttons.   

Helpful tools:
* Postman (https://web.postman.co/) for the analysis and control of WISER
* Node-RED (https://nodered.org/) for automate some jobs
