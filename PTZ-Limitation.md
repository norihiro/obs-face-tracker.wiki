# Face Tracker PTZ Limitations

Currently the PTZ control feature is under development state.
There are some limitations when you use this

- When changing zoom, a user need to adjust gain (`Kp`) of pan and tilt.
  - In future, the gain would be automatically adjusted by the zoom.
    Currently, there is a problem to get current state of zoom through VISCA protocol.
- Supported connection is VISCA-over-IP only.
  - In the future, I'd like to connect through [obs-ptz](https://github.com/glikely/obs-ptz)
    so that user can control both automatically and manually.
    Thinking the case if user has both obs-ptz and obs-face-tracker,
    the camera cannot return inquiries (such as asking current zoom) to both even if VISCA-over-IP.
    This is because VISCA-over-IP is an old protocol that it returns the inquiries in broadcast packet, that means both plugins need to listen the same UDP port on the same machine, which is not allowed by OS.
    This idea would be also useful when obs-ptz support other protocols.
  - [ONVIF](https://www.onvif.org/) is a modern protocol having PTZ control feature.
    It might be helpful to control more advanced way.
