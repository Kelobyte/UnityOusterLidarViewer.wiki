- FilePath: .PCAP file to play. Use relative path to load from Assets/StreamingAssets/. Or absolute path to give exact full path
- ConfigFile: .JSON file for device config (required)
- LoadAtStart: Load pcap file at Start(). If this is disabled, you need to call load yourself
- OusterDataProfile: Data format, need to select this manually for now (until there is feature to detect it from json file)
- CloudMaterial: What material/shader to use for rendering
- CloneMaterial: If you have multiple OusterViewers in scene, need to enable this, so that each viewer uses separate material
- UseLargeFileStreaming: If enabled, stream data from disk, instead of loading complete PCAP in memory
- DisplayPoints: If disabled, points are not rendered

![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/f8a3db21-5797-4b7c-be1f-ca169361f99d)
