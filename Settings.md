### Input Files
- FilePath: .PCAP file to play. Use relative path to load from Assets/StreamingAssets/. Or absolute path to give exact full path
- ConfigFile: .JSON file for device config (required)

### Settings
- LoadAtStart: Load pcap file at Start(). If this is disabled, you need to call load yourself
- OusterDataProfile: Data format, need to select this manually for now (until there is feature to detect it from json file)
- CloudMaterial: What material/shader to use for rendering
- CloneMaterial: If you have multiple OusterViewers in scene, need to enable this, so that each viewer uses separate material
- UseLargeFileStreaming: If enabled, stream data from disk, instead of loading complete PCAP in memory

### Rendering
- DisplayPoints: If disabled, points are not rendered
- RenderOnlyMainCam: If enabled, additional cameras wont render points
- UseCommandBuffer: Render using commandbuffer (this is good if want to have proper render order)
- CamDrawPass: at which point the rendering happens
- ForceDepthBufferPass: Render into depth buffer (currently requires this duplicate rendering to happen)
- CamDepthPass: at which point the rendering happens
- AdditionalCameras: List of cameras that also need to render points using CommandBuffer

### Playback
- AutoPlay: Playback is running
- PlaybackDelay: delay between frames

### Optional
- LoadingIconGameObject: If you want to display loading icon, can assign here and its disabled after load
- PreloadBufferFirst: If you want to fill playbackbuffer first, before playing starts (usually not needed)
- MaxFrameBufferCount: How many frames are allowed in the buffer, if its full, skips current new frame (used for Large File Streaming, 100 seems like a good value
- ShowDebug: Show more debug.log outputs

### PCAPLiveStreamListener
- UseLiveStreaming: Starts listening for live stream data in UDP port
- PortData: What port to listen for data (default is 7502)
- ReceiveBufferSize: Try values with multiplies of your device data packet size (Try increasing this value if your live data is missing points)

![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/f8a3db21-5797-4b7c-be1f-ca169361f99d)
