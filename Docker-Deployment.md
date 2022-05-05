# Docker Deployment
This documentation outlines the process for Docker setup and deployment of the Discord Bot. This assumes you already have Docker installed since there are many different platforms and the installation process varies between them.

## Configuration
You must enable experimental features for Docker before you can specify the image platform to use.  
`sudo nano /etc/docker/daemon.json` This file may not exist but that's okay. Just create it.  
Enter the following contents into the file and save it...  
```json
{
    "experimental": true
}
```

## Docker Image Pull
The Docker image that is generated during the [Github workflow](https://github.com/justcallmekoko/PythonDiscordBot/actions) is are multiplatform so please be sure you specify the correct platform during your Docker pull.  
`docker pull ghcr.io/justcallmekoko/pythondiscordbot:latest --platform <platform/arch>`  
such as...  
`docker pull ghcr.io/justcallmekoko/pythondiscordbot:latest --platform linux/arm64` for Raspberry Pi

## Container Preparation and Deployment