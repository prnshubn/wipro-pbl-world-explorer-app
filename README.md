# World Explorer

Capstone project of the Java Full Stack certification (StackRoute, offered through Wipro). Browse countries, view details, register, log in and bookmark favorites.

## Architecture

| Folder | Port | Role |
| ------ | ---- | ---- |
| `frontend` | 4200 | Angular 13 UI: login, register, profile, recommended countries, country details, search. Country data comes from [REST Countries](https://restcountries.com). |
| `backend/service-registry` | 8761 | Eureka service registry |
| `backend/gateway-service` | 8080 | Spring Cloud Gateway, single entry point |
| `backend/user-service` | 8084 | Registration and JWT login |
| `backend/bookmark-service` | 8082 | Bookmarks per user |
| `docs` | | Architecture diagram, user flow, wireframes, presentation deck and the case study |

The backend uses Java, Spring Boot, Spring Data JPA, MySQL and Eureka. Each service has its own `Dockerfile`, and `docker-compose.yml` lists them.

## Configuration

| Variable | Used by | Purpose |
| -------- | ------- | ------- |
| `JWT_SECRET` | `user-service` | Signs and verifies JWTs. Required; for example `openssl rand -base64 48`. |
| `MYSQL_PASSWORD` | `user-service`, `bookmark-service` | Database password. Empty by default. |
| `MYSQL_USER`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE` | same | Optional. Defaults are in each service's `dbconfig.properties` (`root`, `localhost`, `3306`, `world_explorer`). |

Never commit real values.

## Run

Needs Java, Maven, Node and a local MySQL server with a `world_explorer` database.

```sh
export JWT_SECRET=<secret> MYSQL_PASSWORD=<password>
for s in service-registry gateway-service user-service bookmark-service; do
  mvn -f backend/$s spring-boot:run &    # start service-registry first
done
cd frontend && npm install && npm start  # http://localhost:4200
```
