OctoApp supports a wide range of webcam configurations. All webcam settings are picked up from OctoPrint, Mainsail and Fluidd. There are no webcam settings in OctoApp (except the little settings icon above the webcam view in the app where you can change some visual things).

> [!TIP]
> You can configure as many webcams as you want and use the "switch" button in the lower left of OctoApp's camera image to switch between the webcams.

> [!NOTE]  
> The WearOS app only shows single snapshots in a 5s interval. This is due to hardware limitations of the watch.

## MJPEG
MJPEG (moving JPEG) is a series of JPEG images. It's the most common and basic way a printer webcam works. You can configure the webcam in OctoPrint/Mainsail/Fluidd, nothing special to be done. Make sure to not mix up the "stream" and "snapshot" URLs!

> [!CAUTION]  
> MJPEG has very high bandwidth requirement and can drain your phones battery when used with high resolutions. A 1080p image typically requires up to or exceeding 1 MB per frame, with 30 FPS you are trying to transfer around 30MB/s over WiFi. This can saturate your WiFi and cause connection issues to your printer or even for other devices on the WiFi. Naturally, on mobile you can easily burn through your data plan.

> [!TIP]  
> A maximum resolution of 720p and 15 FPS is recommended, requiring around 2MB/s. Make use of OctoApp's data saver option in the settings icon above the webcam.


|  Platform | Supported  |  
|---|---|
| Android  | ✅ |  
| iOS  | ✅ |  

## WebRTC
WebRTC offers a real time image with high quality and low latency. It uses less bandwidth than MJPEG due to H.264 encoding (typically). WebRTC is natively supported by Mainsail and Fluidd and using the [Camera-Streamer Control](https://plugins.octoprint.org/plugins/camerastreamer_control/) plugin on OctoPrint.

### Supported WebRTC servers
WebRTC does not have a standardized handshake to begin the connection, so OctoApp needs to support the specific WebRTC server.

- [camerastreamer](https://github.com/ayufan/camera-streamer): via [crowsnest](https://github.com/mainsail-crew/crowsnest)on Moonraker and Fluidd, configure with webcam type "WebRTC (camerastreamer)". Via [Camera-Streamer Control](https://plugins.octoprint.org/plugins/camerastreamer_control/) on OctoPrint, select WebRTC in the plugin settings.
- [go2rtc](https://github.com/AlexxIT/go2rtc): Configure in Moonraker and Fluidd with webcam type "go2rtc"
- [Janus](https://janus.conf.meetecho.com/): Configure in Moonraker with webcam type "Janus"

### Setup with Klipper

- Install the latest [crowsnest](https://github.com/mainsail-crew/crowsnest)
- In your `crowsnest.conf` ensure the `mode` of your camera is set as `mode: camera-streamer`
- Configure your camera in the Mainsail / Fluidd settings as "WebRTC (camerastreamer)"

### Setup with OctoPi
- Requires a OctoPi with "the new camera stack" image, not compatible with other OctoPi images
- Install the latest [Camera-Streamer Control](https://plugins.octoprint.org/plugins/camerastreamer_control/)
- After installation, activate WebRTC mode in the plugin settings

### Setup with OctoPi
> [!NOTE]  
> WebRTC might not work via remote access. You can use the data saver option in OctoApp's webcam settings (settings icon above the webcam image) to get a basic image on the go.


|  Platform | Supported | Comment | 
|---|---|---|
| Android  | ✅ | Since version 2.1 |  
| iOS  | ✅ | Since version 2.1 |  


## HLS
HLS is a usually H.264 based live streaming protocol. Compared to MJPEG, HLS offers better picture quality and lower bandwidth consumption. It works by sending video segments to the app which are usually 5 to 10 seconds long. This means there will always be a significant delay in the video. You can configure HLS in OctoPrint/Mainsail/Fluidd by entering a Webcam URL that ends with `.m3u8` or `.m3u`, but there is no native support in the web interfaces. HLS is not supported via OctoEverywhere or ngrok, but you can enable the "Data saver" option in OctoApp which will tell the app to load snapshots from the snapshot URL instead of the video when you are connected via a mobile network and not Wifi.

> [!NOTE]  
> HLS support might be retired in the future in favor of WebRTC

|  Platform | Supported  |  Comment | 
|---|---|---|
| Android  | ✅ |potentially retired soon |  
| iOS  | ❌ | not planned |  

## RTSP
RTSP is a usually H.264 based live streaming protocol and offers live video without a noticable delay. It is not supported via OctoEverywhere or ngrok, but you can enable the "Data saver" option in OctoApp which will tell the app to load snapshots from the snapshot URL instead of the video when you are connected via a mobile network and not Wifi. To make use of RTSP, enter a URL in the OctoPrint/Mainsail/Fluidd webcam settings that starts with `rtsp://` instead of `http://`.

> [!NOTE]  
> RTSP support might be retired in the future in favor of WebRTC

|  Platform  | Supported  |  Comment |
|---|---|---|
| Android  | ✅ | potentially retired soon |  
| iOS  | ❌ | not planned |  