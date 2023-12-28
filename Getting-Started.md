# CONTENTS
- [View Sample PCAP File](https://github.com/Kelobyte/UnityOusterLidarViewer/wiki/Getting-Started#view-sample-pcap-file)
- [Live streaming from Device](https://github.com/Kelobyte/UnityOusterLidarViewer/wiki/Getting-Started#using-livestreaming-from-ouster-device-experimental)

### View Sample PCAP File
- Import Ouster Viewer package from Unity Asset Store into your project (or new project)
- Open "OusterLidarViewer/Scenes/Ouster-Demo.unity" sample scene
- Download sample pcap file from: https://data.ouster.io/sdk-samples/Rev-06-fw23/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.zip *Note Ouster sample data files are licenced as "[CC BY-NC-SA license](https://creativecommons.org/licenses/by-nc-sa/2.0/)"
- Place the pcap & json files inside: "Assets/StreamingAssets/Samples/"
- ![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/cc12f9df-76a1-42c4-91ae-cb3897e3f3d2)
- Confirm that "#OusterViewer"-gameobject, OusterViewer script has FilePath: "Samples/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.pcap"
- Confirm that "#OusterViewer"-gameobject, OusterViewer script has ConfigFile: "Samples/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.json"
- ![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/2b07f630-1675-4ab8-b032-946b2c49394f)
- Press Play!
- You should see this: ![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/c2395f5b-59ce-4eee-9f57-24db27c35871)
- You can compare data with ouster online sample viewer: https://data.ouster.dev/share/D03HJ28ZX3245FQQ

<hr>

### Using LiveStreaming from Ouster Device (***EXPERIMENTAL***)
- From OusterViewer gameobject, Disable "LoadAtStart"
- Enable "UseLiveStreaming" (at the bottom of OusterViewer inspector)
- NOTE: Currently you need to manually assign correct Data Profile in the Inspector *for example "RNG15_RFL8_NIR8" for OS-2-32 Low Data Rate.
- NOTE: Currently you need to manually assign correct JSON profile file *for example "OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.json" and that file should be inside "StreamingAssets/"-folder
- Refer OUSTER documentation on how to connect device to your PC
- Check that port is same as in OusterViewer (default is UDP 7502)
- Press Play