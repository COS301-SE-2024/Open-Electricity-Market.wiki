# Installation manual
## Requirements
### Required software
- Git [Official Instructions here](https://git-scm.com/downloads)
- Docker [Official Instructions here](https://docs.docker.com/get-docker/)
### Other
- Stable Internet connection
## Installation Steps
### Back-end
- Clone repository
```
git clone https://github.com/COS301-SE-2024/Open-Electricity-Market.git
```
- Enter backend folder
```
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
   PASSWORD="<password for agents>"
   ```
   - /market-platform/.env
   ```
   DATABASE_URL=postgres://open_em:<password for open_em>@db/open_em
   GRID_URL=http://simulation:8000
   FRONTEND_URL=<URL of the frontend>
   ```
- In the backend folder run docker compose
```
docker compose up  
```
You now have a running sever :)