# My roomba keeps disconnecting, reconnecting in a loop (filling up the logs)
This behaviour is usually caused by other third-party plug-ins connecting to the Roomba via MQTT. Unfortunately, all Roombas only seem to support one client at a time, disconnecting any other clients trying to connect.

To eliminate this nasty behaviour, you must choose which plug-in you will use to manage your Roombas. (Hopefully this one)

Example:
```
[13/07/2024, 10:44:00] [iRobot] Roomba Roomba went offline...
[13/07/2024, 10:44:00] [iRobot] Roomba Roomba connection closed.
[13/07/2024, 10:44:01] [iRobot] Successfully reconnected to roomba Roomba
[13/07/2024, 10:44:01] [iRobot] Roomba Roomba connection closed.
[13/07/2024, 10:44:02] [iRobot] Successfully reconnected to roomba Roomba
[13/07/2024, 10:44:02] [iRobot] Roomba Roomba connection closed.
[13/07/2024, 10:44:02] [iRobot] Successfully reconnected to roomba Roomba
[13/07/2024, 10:44:03] [iRobot] Roomba Roomba connection closed.
[13/07/2024, 10:44:03] [iRobot] Successfully reconnected to roomba Roomba
```

# Error32: Smart Map mismatch

If you recently updated your Smart map, the room switches in HomeKit have most likely yet to be updated with this latest information. When you change the map (or accept suggestions), an internal ID changes and this is stored in Homebridge. To pass the update into Homebridge (and Homekit), you must re-run the room commands via the App.

<img src="https://github.com/user-attachments/assets/c6ffc23b-7122-4ee7-a26d-8326cc4705e8" width="300" />

# I have a switch on my Roomba referencing a map I no longer have

For now, the only solution is to clear the cached accessory in Homebridge.

![Screenshot 2024-07-15 at 20 12 41](https://github.com/user-attachments/assets/6d08f0b7-2fff-4b78-b49b-cb7c40c118d8)

