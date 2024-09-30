# Installation manual
## Requirements
### Required software
- **Git** [Official Instructions here](https://git-scm.com/downloads)
- **Docker** [Official Instructions here](https://docs.docker.com/get-docker/)
  - **Docker Desktop** on Windows requires **WSL** by default [Official Instructions here](https://learn.microsoft.com/en-us/windows/wsl/install)
### Other
- Stable Internet connection
### Note
- If the installation is being done on a **Windows** machine, it is recommended that the installation be done entirely within **WSL**
  - **WSL Integration** should be enabled for the default **WSL** distro, allowing you to run **Docker** commands from within **WSL**
    - If it is not or if you are not using your default **WSL** distro it may be necessary to enable **WSL Integration** manually. This can be done in 
**Docker Desktop** by going to **Settings > Resources > WSL Integration** [Further information here](https://docs.docker.com/desktop/wsl/#enabling-docker-support-in-wsl-2-distros)
## Installation Steps
1. Clone repository
```bash
git clone https://github.com/COS301-SE-2024/Open-Electricity-Market.git
```
2. Enter backend directory
```bash
cd Open-Electricity-Market/backend
```
3. Add required environment files (Paths specified from backend folder)
   1. /db.env
   ```env
   POSTGRES_PASSWORD=<password for postgres>
   OPEN_EM_PASS=<password for open_em>
   ```
   2. /agent/.env
   ```env
   PASSWORD=<password for agents>
   DATABASE_URL=postgres://open_em:<password for open_em>@db/open_em
   FRONTEND_URL=https://site.localhost
   JWT_SECRET=<secret for JWT encryption>
   GRID_PASS=<shared secret between agent and simulation>
   ```
   3. /market-platform/.env
   ```env
   DATABASE_URL=postgres://open_em:<password for open_em>@db/open_em
   GRID_URL=http://simulation:8000
   AGENT_URL=http://agent:8002
   FRONTEND_URL=https://site.localhost
   JWT_SECRET=<secret for JWT encryption>
   ```
   4. /simulation/.env
   ```env
   DATABASE_URL=postgres://open_em:<password for open_em>@db/open_em
   JWT_SECRET=<secret for JWT encryption>
   GRID_PASS=<shared secret between agent and simulation>
   ```
   5. /ml-api/app/models/price/.env
   ```env
   DB_DATABASE="open_em"
   DB_USER="open_em"
   DB_PASSWORD="<password for open_em>"
   DB_HOST="<IP address or URL of database>"
   DB_PORT="5432"
   FRONTEND_URL=https://site.localhost
   ```
4. Return to the root directory of the project
```bash
cd ..
```
5. Replace the contents of Frontend/src/lib/config.js with the following:
  ```js
  // config.js
  export const API_URL_GRID = "https://grid.site.localhost";
  export const API_URL_MARKET = "https://market.site.localhost";
  export const API_URL_AGENT = "https://agent.site.localhost";
  export const API_URL_ML = "https://ml.site.localhost";
  export const COOKIE_DOMAIN = "site.localhost";
  ```
  - Here's an example command for editing config.js:
  ```bash
  nano Frontend/srs/lib/config.js
  ```
  - If you left the root directory of the project to edit config.js, return to the root directory of the project
6. Create the caddy_data volume
```bash
docker volume create caddy_data
```
7. In the root of the project run docker compose
```bash
docker compose up  
```
9. Copy the generated Caddy root certificate and Update certificate authorities (More information can be found [here](https://caddyserver.com/docs/running#local-https-with-docker))  
- The following command is for Linux Installations
```bash
docker cp amplify-caddy-1:/data/caddy/pki/authorities/local/root.crt /usr/local/share/ca-certificates/root.crt && sudo update-ca-certificates
```
- On Windows Installations, the following command must be entered in a Command Prompt window that is being run as an Administrator
```bash
docker cp amplify-caddy-1:/data/caddy/pki/authorities/local/root.crt %TEMP%/root.crt && certutil -addstore -f "ROOT" %TEMP%/root.crt
```
10. Add the following entries to the hosts file (typically found at /etc/hosts on Linux based systems)
```
127.0.0.1 site.localhost
127.0.0.1 market.site.localhost
127.0.0.1 grid.site.localhost
127.0.0.1 agent.site.localhost
127.0.0.1 ml.site.localhost
```
- On Windows it is recommended to use the PowerToys Hosts File Editor, more information can be found [here](https://learn.microsoft.com/en-us/windows/powertoys/#hosts-file-editor)  

You now have a running sever :)  
The website can be accessed using https://site.localhost and requests can be sent to the APIs at https://market.site.localhost and https://grid.site.localhost  
A user manual for the site can be found [here](https://drive.google.com/file/d/1cwd0825UdNOTkrD7H-Fb6b-BBc5QnTlH/view?usp=sharing)