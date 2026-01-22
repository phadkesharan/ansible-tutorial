# On Host Installation Multi Node using Ansible


1. Ensure Prerequists are installed 
- python3 pip3 sshd and ansible on control node
- python3 pip3 sshd on managed node
- Ensure SSH configured across the nodes with access to private key 

2. Install Dependencies
- Aspnet for running dotnet webAPIs
- GStreamer for VPM Service
- Supervisor process contoller for running and managing dotnet webAPIs
- Nginx to serve as reverse proxy
- Other helper services : mediamtx, keycloak, postgres