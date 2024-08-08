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
   POSTGRES_PASSWORD="koos@123"
   OPEN_EM_PASS="koos"
   ```
   - /agent/.env
   ```
   PASSWORD="koos@1234"
   ```
   - /market-platform/.env
   ```
   DATABASE_URL=postgres://open_em:koos@$DATABASEHOST/open_em
   GRID_URL=http://$GRIDDOMAIN:8000
   FRONTEND_URL=http://$GRIDDOMAIN:8000
   ```
- In the backend folder run docker compose
```
docker compose up  
```
You now have a running sever :)





