## Face Tracker Monitor

Version 0.5.1 adds a source that displays face detection and tracking status.
In the monitor source, you can watch the tracking status without affecting program.
It will be useful to combine with [obs-source-dock](https://github.com/exeldro/obs-source-dock).

## How to add
To add the source, you have two options; build with option `ENABLE_MONITOR_USER`, or use obs-websocket to add the source.

### Compile with `ENABLE_MONITOR_USER` (option 1)
Add `-DENABLE_MONITOR_USER=ON` to cmake option.

### Add through obs-websocket
1. Install [obs-websocket](https://github.com/obsproject/obs-websocket).
2. Send this command
```
CreateSource {"sourceName": "Face Tracker Monitor", "sourceKind": "face_tracker_monitor", "sceneName": "Scene"}
```

## Future plan

Implementation of dock is in progress. Once the dock is implemented, the monitor source will be available on the dock.
