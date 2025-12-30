# CCC MediaMTX Video Server

**Free, open-source video streaming server for CCC operations.**

## Server Location

| Property | Value |
|----------|-------|
| **Mac Desktop IP** | `10.0.0.217` |
| **Same server as** | Helpdesk Pro |
| **OS** | macOS |

## Ports

| Service | Port | Purpose |
|---------|------|---------|
| RTSP | `8554` | Cameras, drones, VLC |
| RTMP | `1935` | OBS, streaming software |
| HLS | `8888` | Web browser playback |
| WebRTC | `8889` | Low-latency web viewing |
| API | `9997` | Management |

## View Streams

| Stream | Browser URL |
|--------|-------------|
| Drone 1 | `http://10.0.0.217:8888/drone1` |
| Lobby | `http://10.0.0.217:8888/lobby` |
| Live | `http://10.0.0.217:8888/live` |

## Resources

- [MediaMTX GitHub](https://github.com/bluenviron/mediamtx)
- [Setup Documentation](../../CCC_Business_Docs/05_Team_Tasks/mediamtx-server/)

---

*CCC Operations - Triple C Consulting*
