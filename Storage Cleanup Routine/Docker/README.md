**Docker Commands**

**5/12/2026**
 - **Prune unused docker images and image cache**
    - docker system prune -a
   
- **To clear unused volumes**
   - docker system prune -a --volumes

- **Terminating all running WSL2 distributions, including Docker desktop's internal Linux backend**
     - wsl --shutdown


- **Reclaim Docker Virtual Disk Space(Run Powershell as Administrator)**
*(Quit Docker Desktop from the system tray before running)*
   -  Optimize-VHD -Path "$env:LOCALAPPDATA\Docker\wsl\disk\docker_data.vhdx" -Mode Full
