> [!WARNING]  
You can't use the Docker version of the OctoApp plugin with OctoPrint. Please install it via the OctoPrint plugin manager

> [!NOTE]  
If you are using a BambuLab X, H or P2 series printer and OctoApp on Android consider adding [this workaround](https://github.com/crysxd/OctoApp-Plugin/wiki/Installation-for-BambuLab#workaround-for-rtsp-cameras-with-octoapp-for-android) for the printer's RTSP camera to your Docker file

You can use Docker to run the OctoApp Companion image `ghcr.io/crysxd/octoapp-plugin`. Please use the [Docker Compose file](https://github.com/crysxd/OctoApp-Plugin/blob/release/docker-compose.yml) and uncomment the relevant sections. 

The docker image is hosted in the GitHub registry:
https://github.com/crysxd/OctoApp-Plugin/pkgs/container/octoapp-plugin