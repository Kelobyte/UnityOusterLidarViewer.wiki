### View Sample Data
- Import Ouster Viewer package from Unity Asset Store into your project (or new project)
- Open "OusterLidarViewer/Scenes/Ouster-Demo.unity" sample scene
- Download sample pcap file from: https://data.ouster.io/sdk-samples/Rev-06-fw23/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.zip *Note Ouster sample data files are licenced as "[CC BY-NC-SA license](https://creativecommons.org/licenses/by-nc-sa/2.0/)"
- Place the pcap & json files inside: "Assets/StreamingAssets/Samples/"
- ![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/cc12f9df-76a1-42c4-91ae-cb3897e3f3d2)
- Confirm that "#OusterViewer"-gameobject, OusterViewer script has FilePath: "Samples/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.pcap"
- Confirm that "#OusterViewer"-gameobject, OusterViewer script has ConfigFile: "Samples/OS1-128_Rev-06_fw23_Urban-Drive_Dual-Returns.json"
- Press Play!
- You should see this: ![image](https://github.com/Kelobyte/UnityOusterLidarViewer/assets/5438317/c2395f5b-59ce-4eee-9f57-24db27c35871)
