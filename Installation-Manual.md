# Installation manual
## Requirements
### Required software
- **Git** [Official Instructions here](https://git-scm.com/downloads)
- **Docker** [Official Instructions here](https://docs.docker.com/get-docker/)
  - Docker Desktop on Windows requires **WSL** by default. [Official Instructions here](https://learn.microsoft.com/en-us/windows/wsl/install)
### Other
- Stable Internet connection
## Installation Steps
- Clone repository
```bash
git clone https://github.com/COS301-SE-2024/Open-Electricity-Market.git
```
- Enter backend folder
```bash
cd Open-Electricity-Market/backend
```
- Add required environment files (Paths specified form backend folder)
   - /db.env
   ```
   POSTGRES_PASSWORD=<password for postgres>
   OPEN_EM_PASS=<password for open_em>
   ```
   - /agent/.env
   ```
   PASSWORD=<password for agents>
   ```
   - /market-platform/.env
   ```
   DATABASE_URL=postgres://open_em:<password for open_em>@db/open_em
   GRID_URL=http://simulation:8000
   FRONTEND_URL=<URL of the frontend>
   ```
- Create the caddy_data volume
```bash
docker volume create caddy_data
```
- In the root of the project run docker compose
```bash
docker compose up  
```
You now have a running sever :)