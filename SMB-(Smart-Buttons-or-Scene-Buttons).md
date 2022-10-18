## Intro
WISER by Feller has wonderful scene buttons. However, these do not send any actions via the web socket. So that we can use them in Homebridge, we have to ensure that they serve the web socket interface.   
## WS Script
We can do this by assigning a job to the button that calls a Python script that passes the action via web service.
1. Create a file, I call this ws_smb.py, an past this code to it:
`import websockets   
 import uasyncio
 async def ws_task(argv):
   await websockets.Connection.push_event('/api', {'smb': {'id': argv[2], 'action': argv[0], 'type': argv[1]}})`


`def onButtonEvent(*argv):`
    `loop = uasyncio.get_event_loop()`
    `loop.run_until_complete(ws_task(argv))`

