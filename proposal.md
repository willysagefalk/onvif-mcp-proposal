# MCP Specification Proposal for ONVIF Cameras

## 1 Introduction

**ONVIF** is a global forum that provides and promotes standardized interfaces for IP‑based security products.  The ONVIF specifications describe Web‑service interfaces that allow clients and devices from different vendors to interoperate.  The standards cover topics such as system settings, querying services and capabilities, device discovery, network configuration, video and audio streaming, event handling, pan‑tilt‑zoom (PTZ) control, recording controls, access controls and analytics【774761292149458†L176-L193】.  Standardized interfaces allow system integrators and end‑users to mix devices and software from multiple manufacturers【774761292149458†L135-L142】.

The **Model Context Protocol (MCP)** is an open protocol that enables language‑model applications to integrate external data sources and tools.  MCP defines JSON‑RPC‑based messages to share context, expose tools and resources, and negotiate capabilities between hosts (LLM applications), clients (connectors) and servers (services).  MCP servers provide resources, prompts and tools to clients; security and user consent are fundamental principles【862364655287533†L68-L103】.  MCP emphasises explicit user consent for data access and tool execution【862364655287533†L146-L175】.

This document proposes an **MCP server specification** for **ONVIF‑conformant cameras**.  The goal is to expose camera capabilities to large language models via standardized MCP resources and tools while preserving user control and security.

## 2 ONVIF Services and Supported Functions

ONVIF defines several web services.  The tables below summarise the service categories and the important functions supported in modern ONVIF devices.  Only high‑level functions are listed; the ONVIF features list includes dozens of operations such as adding filters or loading certificates【951963618247170†L175-L237】, but the functions below represent the core capabilities that an MCP server should expose.

### 2.1 Device Management Service

The device management service provides generic operations for discovering and configuring a device:

| Category | Example functions (ONVIF names) | Notes |
| --- | --- | --- |
| **Service enumeration & capabilities** | `GetServices`, `GetCapabilities` | Returns the services hosted by the device and their capabilities【951963618247170†L71-L112】. |
| **System information** | `GetDeviceInformation` | Retrieves basic information such as manufacturer, model and firmware version【951963618247170†L175-L237】. |
| **Network configuration** | `GetNetworkInterfaces`, `SetNetworkInterfaces`, `GetHostname`, `SetHostname`, `GetNTP`, `SetNTP` | Manage network interfaces, host names and NTP settings【951963618247170†L175-L237】. |
| **User management** | `GetUsers`, `CreateUsers`, `DeleteUsers`, `SetUser` | Manage user accounts and credentials【951963618247170†L175-L237】. |
| **System control** | `SystemReboot`, `StartFirmwareUpgrade`, `SetSystemDateAndTime` | Reboot and maintain the device【951963618247170†L175-L237】. |

### 2.2 Media Service (v1) and Media2 Service (v2)

These services configure audio/video sources and provide streaming URIs.  According to the ONVIF feature list, the media services support multiple video codecs (JPEG, H.264, H.265), audio codecs (G.711, AAC, G.726) and real‑time streaming via RTP/UDP, RTSP/TCP, HTTP and multicast【951963618247170†L99-L121】.

| Category | Example functions | Notes |
| --- | --- | --- |
| **Profile and configuration management** | `GetProfiles`, `GetProfile`, `CreateProfile`, `DeleteProfile` | Profiles group audio and video configuration settings【951963618247170†L258-L327】. |
| **Video/audio configuration** | `GetVideoEncoderConfigurations`, `SetVideoEncoderConfiguration`, `GetAudioEncoderConfigurations`, `SetAudioEncoderConfiguration`, `GetVideoSources`, `GetVideoSourceConfiguration` | Retrieve or change encoding settings such as resolution, bitrate and frame rate【951963618247170†L258-L327】. |
| **Streaming & snapshot URIs** | `GetStreamUri`, `GetSnapshotUri`, `StartMulticastStreaming`, `StopMulticastStreaming` | Provide URLs for video streams (RTSP, HTTP, etc.) and still snapshots【951963618247170†L258-L327】. |
| **On‑screen display (OSD)** | `CreateOSD`, `GetOSDs`, `SetOSD`, `DeleteOSD` | Manage OSD elements such as labels or timestamps【951963618247170†L258-L335】. |

### 2.3 PTZ (Pan‑Tilt‑Zoom) Service

PTZ functions allow the client to control camera orientation and zoom.  The ONVIF feature list specifies absolute, relative and continuous moves, presets and tours【951963618247170†L129-L139】:

| Category | Example functions | Notes |
| --- | --- | --- |
| **Motion control** | `ContinuousMove`, `AbsoluteMove`, `RelativeMove`, `Stop` | Move the camera continuously or to specified positions【951963618247170†L129-L139】. |
| **Presets and tours** | `GetPresets`, `SetPreset`, `GotoPreset`, `RemovePreset`, `GetPresetTours`, `CreatePresetTour`, `OperatePresetTour` | Save positions and run automatic tours【951963618247170†L129-L139】【951963618247170†L258-L375】. |
| **Home position** | `SetHomePosition`, `GotoHomePosition` | Define and return to a home position. |
| **Configuration** | `GetConfigurations`, `SetConfiguration`, `GetConfigurationOptions` | Manage PTZ nodes and limits【951963618247170†L258-L375】. |

### 2.4 Event Service

The event service lets clients subscribe to device notifications.  Supported functions include creating pull‑point subscriptions, subscribing and unsubscribing, pulling messages and querying event properties【951963618247170†L336-L350】.  Devices may provide tampering, motion or scene‑change events【951963618247170†L147-L152】.

### 2.5 Imaging Service

Imaging functions adjust camera image parameters.  Operations include `GetImagingSettings`, `SetImagingSettings`, `GetMoveOptions`, `Move` and `Stop`【951963618247170†L378-L386】.

### 2.6 Analytics Service

Analytics services allow rule engines and modules to be configured.  Supported functions include `GetAnalyticsModules`, `ModifyAnalyticsModules`, `CreateRules`, `DeleteRules`, `GetRules` and `GetSupportedRules`【951963618247170†L387-L400】.

### 2.7 Recording, Search & Replay Services

ONVIF also defines services for recording control, recording search and replay.  Key functions include `GetRecordings`, `CreateRecordingJob`, `GetRecordingJobState`, `SetRecordingJobConfiguration` for controlling recordings; `FindRecordings`, `GetRecordingInformation` and `GetRecordingSearchResults` for searching; and `GetReplayUri` and `SetReplayConfiguration` for replaying recorded streams【951963618247170†L421-L451】.

## 3 Proposed MCP Server Design for ONVIF Cameras

An MCP server for ONVIF cameras acts as a bridge between ONVIF devices and LLM applications.  It communicates with cameras via ONVIF SOAP/HTTP APIs and exposes resources and tool functions via MCP.  The design should follow MCP principles of explicit user consent and security【862364655287533†L146-L175】.

### 3.1 Resources

Resources provide structured data that models can access without triggering side‑effects.  For ONVIF cameras, the server can offer:

- **Camera Resource (`onvif:camera`)** – describes a camera with identifiers (ONVIF address, name, manufacturer, model), available services, capabilities and status (online/offline).  Populated using `GetDeviceInformation`, `GetServices` and `GetCapabilities`.
- **Profile Resource (`onvif:profile`)** – represents a media profile containing audio/video configuration.  Fields include profile token, name, resolution, encoding, frame rate and a list of stream URIs.
- **Stream Resource (`onvif:stream`)** – provides a streaming URI and associated metadata (codec, transport).  Derived from `GetStreamUri` and includes whether the stream is live or recorded.
- **Event Resource (`onvif:event`)** – describes active event subscriptions and delivers notifications (e.g., motion or tampering events).  Includes subscription ID and event types.
- **Preset Resource (`onvif:preset`)** – stores a PTZ preset name and coordinates.
- **Recording Resource (`onvif:recording`)** – contains recording identifiers, start/end times and track information.  Derived from the recording service functions.

These resources enable language models to browse available cameras, streams, presets or recordings without invoking side‑effects.

### 3.2 Tools

MCP tools correspond to ONVIF service operations that cause side‑effects (e.g., moving the camera, changing settings).  Each tool should define a JSON schema for parameters and return values.  The following table outlines suggested tools and their purpose:

| Tool name | Description | Parameters | Example ONVIF call |
| --- | --- | --- | --- |
| **`onvif.get_device_info`** | Returns basic device information and capabilities. | `{ "deviceUri": string }` – URI of the ONVIF device. | `GetDeviceInformation`, `GetCapabilities` |
| **`onvif.list_profiles`** | Lists media profiles available on a camera. | `{ "deviceUri": string }` | `GetProfiles` |
| **`onvif.get_stream_uri`** | Returns a streaming URI for a given profile. | `{ "deviceUri": string, "profileToken": string, "protocol": string }` – protocol can be `rtsp`, `rtsp/udp`, `http` etc. | `GetStreamUri` |
| **`onvif.get_snapshot_uri`** | Returns a snapshot (JPEG) URI. | `{ "deviceUri": string, "profileToken": string }` | `GetSnapshotUri` |
| **`onvif.set_video_encoding`** | Modifies the video encoder configuration for a profile. | `{ "deviceUri": string, "profileToken": string, "encoding": string, "resolution": {"width": number, "height": number}, "bitrate": number, "frameRate": number }` | `SetVideoEncoderConfiguration` |
| **`onvif.continuous_move`** | Moves the camera continuously. | `{ "deviceUri": string, "profileToken": string, "panSpeed": number, "tiltSpeed": number, "zoomSpeed": number, "timeoutMs": number }` | `ContinuousMove` |
| **`onvif.relative_move`** | Moves the camera by a relative offset. | `{ "deviceUri": string, "profileToken": string, "panOffset": number, "tiltOffset": number, "zoomOffset": number }` | `RelativeMove` |
| **`onvif.absolute_move`** | Moves the camera to an absolute position. | `{ "deviceUri": string, "profileToken": string, "pan": number, "tilt": number, "zoom": number }` | `AbsoluteMove` |
| **`onvif.stop`** | Stops ongoing PTZ movement. | `{ "deviceUri": string, "profileToken": string }` | `Stop` |
| **`onvif.set_preset`** | Creates or updates a PTZ preset. | `{ "deviceUri": string, "profileToken": string, "presetName": string }` | `SetPreset` |
| **`onvif.goto_preset`** | Moves the camera to a preset. | `{ "deviceUri": string, "profileToken": string, "presetToken": string }` | `GotoPreset` |
| **`onvif.subscribe_events`** | Subscribes to events of a certain type (e.g., motion or tampering). | `{ "deviceUri": string, "eventFilter": string }` – filter is an XPath or topic expression. | `Subscribe`, `PullMessages` |
| **`onvif.set_imaging_settings`** | Adjusts imaging parameters such as exposure, focus or IR cut filter. | `{ "deviceUri": string, "videoSourceToken": string, "settings": object }` | `SetImagingSettings` |
| **`onvif.create_recording_job`** | Creates or modifies a recording job. | Parameters include device URI, schedule, tracks, recording token. | `CreateRecordingJob`, `SetRecordingJobConfiguration` |
| **`onvif.get_recordings`** | Lists available recordings on the device or server. | `{ "deviceUri": string }` | `GetRecordings` |
| **`onvif.get_replay_uri`** | Retrieves a URI to replay a recorded stream. | `{ "deviceUri": string, "recordingToken": string }` | `GetReplayUri` |

### 3.3 Prompts and Workflow Templates

MCP servers may provide **prompts** that assist models in using tools safely.  For example, the server could provide a prompt template describing the typical workflow for playing a live stream: list profiles, ask the user which profile to use, call `onvif.get_stream_uri` and then present the RTSP URI to a media player.  Another prompt could guide the user through adjusting PTZ: ask for direction and speed, call `onvif.continuous_move`, wait, and then call `onvif.stop`.

### 3.4 Security & Consent Considerations

Because ONVIF operations can change camera settings or move the camera, the MCP server **must obtain explicit user consent** before executing any tool.  In MCP terms, hosts should request confirmation from users before the server performs side‑effect‑causing operations such as moving the camera or altering configurations【862364655287533†L146-L175】.  Additionally, access to video streams and user credentials should be protected.  The server should implement robust authentication for connecting to cameras (e.g., WS‑Username token with digest authentication【951963618247170†L71-L83】) and ensure that streaming URIs are only shared with authorized parties.

## 4 Conclusion

This proposal outlines how ONVIF cameras can be integrated into the Model Context Protocol.  By modelling cameras, profiles, streams and recordings as MCP resources and exposing ONVIF operations as MCP tools, language‑model applications can discover and control cameras in a structured, secure and user‑consented manner.  The high‑level functions listed here correspond to the core ONVIF services currently available【951963618247170†L71-L162】 and align with the categories identified by ONVIF (discovery, device, media, imaging, analytics, events and PTZ)【114670715189157†L85-L124】.  Future work may expand the tool set to cover additional ONVIF specifications or tailor the resources and prompts for specific applications.
