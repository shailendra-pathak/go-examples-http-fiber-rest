# go-examples-http-fiber-rest
Sample Go HTTP API using Fiber, MySQL (database/sql), and internal/ packaging: bootstrap wires routes; the user module uses handler → service → repository with dependency injection (no global DB in handlers).
Tech stack
Language: Go (see go.mod for exact version)
HTTP: Fiber v2
Database: MySQL via database/sql + github.com/go-sql-driver/mysql
Config: environment variables, optional .env loading in config.ConnectDB()
Module name: go-learning (change when you publish under your GitHub org/user)
Features
MySQL connection at startup; server fails fast if DB is unavailable
Central route registration via internal/bootstrap
User API:
GET /api/users – list users (JSON)
Project structure
cmd/app/main.go              # Entry: DB connect, Fiber app, bootstrap routes, listen :8080
config/config.go             # DB connection (DSN, Ping), env / .env
internal/bootstrap/routes.go # Registers feature modules (user, future order/product, …)
internal/user/               # User domain
  model.go                   # User struct
  repository.go              # SQL queries
  service.go                 # Business/use-case layer
  handler.go                 # HTTP layer (Fiber)
  routes.go                  # Wires repo → service → handler, mounts routes
go.mod / go.sum
Design choices: layered internal packages, DI by passing *sql.DB into RegisterRoutes, no need to import every submodule from main.go once bootstrap grows.

Configuration
Expected environment variables (used in config):

DB_HOST
DB_PORT
DB_USER
DB_PASSWORD
DB_NAME
Optional: .env in repo root (if you use godotenv). Do not commit real secrets; add .env to .gitignore and document a .env.example only if you add that file.

How to run locally
# From repo root
go run ./cmd/app
Server listens on :8080 (as in main.go).

Prerequisites: MySQL running, users table matching your SELECT columns (id, first_name, last_name, email, password, created_at, updated_at).
