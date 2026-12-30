# Architecture

A Homebridge platform plugin that exposes Gardena Bluetooth water controls to HomeKit as irrigation valves. It runs inside the Homebridge process and talks to each device over that machine's Bluetooth radio, with no hub or cloud. [README.md](README.md) covers setup, user-facing behaviour and limits.

## Topology

```mermaid
flowchart LR
    home["Home app"] <-->|"HAP"| hb["Homebridge"]
    subgraph plugin["Plugin"]
        platform["GardenaPlatform"]
        accessory["GardenaValveAccessory, one per device"]
        connection["GardenaConnection, one per device"]
        protocol["Protocol"]
    end
    hb -->|"config, cached accessories, lifecycle events"| platform
    hb <-->|"characteristic get, set and update"| accessory
    platform -->|"creates, then attaches once seen"| accessory
    platform -->|"scans for adverts"| radio["Bluetooth adapter (noble)"]
    accessory -->|"transactions"| connection
    accessory -->|"UUIDs and codecs"| protocol
    platform -->|"advert check"| protocol
    connection -->|"GATT, through one shared queue"| radio
    radio <-->|"BLE"| device["Gardena device"]
```

- `GardenaPlatform` ([src/platform.ts](src/platform.ts)): syncs HomeKit accessories with the configured devices, scans, and attaches a connection to each one it sees.
- `GardenaValveAccessory` ([src/accessory.ts](src/accessory.ts)): the Valve and Battery services, cached state, polling and commands.
- `GardenaConnection` ([src/connection.ts](src/connection.ts)): connects on demand and serialises all GATT work.
- Protocol ([src/protocol.ts](src/protocol.ts)): GATT UUIDs, value codecs and advert detection, ported from [gardena-bluetooth](https://github.com/elupus/gardena-bluetooth/blob/main/gardena_bluetooth/const.py).

## Main flow

From startup to a watering command:

```mermaid
sequenceDiagram
    participant H as Home app
    participant P as GardenaPlatform
    participant A as GardenaValveAccessory
    participant C as GardenaConnection
    participant D as Gardena device
    P->>A: Create for each configured device
    P->>D: Scan in 30 s windows
    D-->>P: Advert
    P->>A: attach(connection, pollInterval)
    loop "Every pollInterval"
        A->>C: transaction(read)
        C->>D: Connect if needed, read state, time left, battery
        A-->>H: Update characteristics
    end
    H->>A: Turn on
    A-->>H: Show as running
    A->>C: transaction(write duration)
    C->>D: Write remaining open time
    alt "Write succeeds"
        A->>C: Poll again after 3 s to confirm
    else "Write fails"
        A-->>H: Revert to previous state
    end
```

Stopping is the same write with `0`. A running valve also gets one extra poll 5 s after its run is due to end.

## Lifecycle

Whether a configured device can be read and controlled:

```mermaid
stateDiagram-v2
    state "Not seen yet" as Pending
    state "Attached, never read" as Attached
    state "Live" as Live
    state "No Response" as Lost
    state "Unsupported, polling stopped" as Unsupported
    [*] --> Pending: "listed in config"
    Pending --> Attached: "seen in a scan"
    Attached --> Live: "poll succeeds"
    Attached --> Unsupported: "no valve state characteristic"
    Live --> Lost: "3 failed polls in a row"
    Lost --> Live: "poll succeeds"
```

HomeKit sees "No Response" in every state except Live, and on or off commands are rejected there. Choosing a duration works in any state. Only polls count towards the failure limit, not failed writes.

## Boundaries and constraints

- **HomeKit requests never wait on Bluetooth.** Reads come from the cache and commands return before the write. A BLE connect can outlast HomeKit's request timeout, which shows as "No Response".
- **All GATT work goes through `GardenaConnection.transaction`.** Many adapters reject a second connection attempt while one is in flight, so one queue covers every device. Scanning is not part of that queue.
- **A slow device delays the others.** A transaction can hold the queue for 30 s, plus up to 5 s to disconnect. Polls are queued on a fixed interval even if the previous one hasn't finished.
- **Connections are short.** The device runs on batteries and accepts one controller at a time, so the link drops after 5 s idle. A held link would drain it and lock out other controllers.
- **Accessory identity comes from the address.** The HomeKit UUID is derived from the normalised `address`. Changing that derivation, or a device's address, replaces the accessory.
- **The config is the source of truth.** A cached accessory whose address is no longer in `devices` is unregistered at startup.
- **A handler is built before its accessory is published**, because the handler adds the HomeKit services.
- **Only the classic valve service is supported.** Devices that use the newer hybrid protocol are detected and left unpolled.

## Key decisions

| Chosen | Rejected | Why |
|---|---|---|
| Poll, then disconnect | Holding the connection open for live updates | It drains the device's batteries. The cost is that a button press on the device shows up only at the next poll. |
| Answer HomeKit from cache and write in the background | Waiting for the BLE round trip | It takes seconds and would make the Home app show "No Response". |
| Start watering by writing the remaining time | | The device runs the timer itself, so it stops on schedule even if Homebridge goes offline. |
| Recognise a device by company id or Gardena service UUID | Company id only | At weak signal the scan response carrying the id is often lost ([#1](https://github.com/wezzcoetzee/gardena-plugin/pull/1)). |
| Trust a configured address whatever it advertises | Requiring a Gardena marker | The same weak-signal case stopped a configured device from attaching ([#1](https://github.com/wezzcoetzee/gardena-plugin/pull/1)). |
