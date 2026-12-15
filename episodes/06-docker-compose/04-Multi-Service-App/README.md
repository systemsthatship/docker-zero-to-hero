cd episodes/06-docker-compose/04-multi-service-app

# Start both containers
docker compose up -d

# Check both services
docker compose ps

# View logs
docker compose logs -f

# View WordPress logs
docker compose logs -f wordpress

# View database logs
docker compose logs -f db

# Stop and remove containers
docker compose down
