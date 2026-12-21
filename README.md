# Inception

**Inception** is a system administration and containerization project from the **42 School** curriculum. The goal is to design, configure, and orchestrate a small, multi-service web infrastructure from scratch using **Docker** and **Docker Compose** inside a Virtual Machine—without relying on pre-built official application images.

## 🏗️ Infrastructure Architecture

All services run inside a dedicated Docker network (`inception`), isolated from the host except for a single encrypted entry point on port **443**.

```text
                        [ External Client ]
                                 │
                          HTTPS (Port 443)
                                 ▼
                    ┌─────────────────────────┐
                    │          NGINX          │
                    │  (TLSv1.2 / TLSv1.3)    │
                    └────────────┬────────────┘
                                 │ FastCGI (Port 9000)
                                 ▼
                    ┌─────────────────────────┐
                    │   WordPress + PHP-FPM   │
                    └────────────┬────────────┘
                                 │ TCP (Port 3306)
                                 ▼
                    ┌─────────────────────────┐
                    │         MariaDB         │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              ▼                                     ▼
   [ WordPress Volume ]                    [ MariaDB Volume ]
  (/home/<login>/data/...)                (/home/<login>/data/...)
```

### Core Services

* **NGINX:** Acts as the sole entry point to the infrastructure, configured with a self-signed SSL/TLS certificate supporting only **TLSv1.2** and **TLSv1.3**. Routes PHP requests to WordPress via FastCGI.
* **WordPress + PHP-FPM:** Hosts the WordPress application without NGINX bundled inside the same container, automatically configured via `wp-cli` on first startup.
* **MariaDB:** Stores all WordPress database tables and user records, isolated from direct external network access.

*(Note: If you implemented bonus services such as Redis cache, FTP server, Adminer, or a static website, you can list them right here!)*

## 📋 Project Rules & Constraints

* **Custom Images Only:** Every container is built from its own custom `Dockerfile` based on the penultimate stable version of **Alpine** or **Debian** (no pulling pre-made `wordpress`, `nginx`, or `mariadb` images from Docker Hub).
* **No `latest` Tags:** All base OS images use explicit, pinned version tags.
* **Proper PID 1 Management:** Containers run services in the foreground without infinite loops (`tail -f`, `sleep infinity`, `while true`), ensuring clean signal handling (`SIGTERM`/`SIGQUIT`).
* **Persistent Storage:** Named Docker volumes map directly to `/home/<login>/data/` on the host VM so data survives container rebuilds.
* **Environment Security:** Credentials, domain names, and database configurations are injected via a local `.env` file (excluded from Git).

## 🛠️ Prerequisites & Setup

### 1. Prerequisites

* A Linux Virtual Machine with **Docker**, **Docker Compose**, and **Make** installed.
* Local domain resolution configured in `/etc/hosts`:
  ```bash
  sudo sh -c 'echo "127.0.0.1 <login>.42.fr" >> /etc/hosts'
  ```

### 2. Environment Configuration

Create a `.env` file inside the `srcs/` directory before building:

```env
DOMAIN_NAME=<login>.42.fr

# MariaDB Configuration
MYSQL_DATABASE=wordpress
MYSQL_USER=wp_user
MYSQL_PASSWORD=your_db_password
MYSQL_ROOT_PASSWORD=your_root_password

# WordPress Admin & Regular User
WP_TITLE=Inception
WP_ADMIN_USER=supervisor
WP_ADMIN_PASSWORD=your_admin_password
WP_ADMIN_EMAIL=admin@42.fr

WP_USER=author
WP_USER_PASSWORD=your_user_password
WP_USER_EMAIL=author@42.fr
```

### 3. Build & Run

Use the root `Makefile` to orchestrate the data directories, image builds, and containers:

```bash
make         # Creates host volume directories, builds images, and starts containers
make down    # Stops and removes running containers
make re      # Rebuilds images from scratch and restarts the infrastructure
make clean   # Stops containers and removes Docker images/networks
make fclean  # Full cleanup including persistent host volume data
```

Once running, access the site in your browser at:
`https://<login>.42.fr`

## 📂 Repository Structure

```text
inception/
├── Makefile
└── srcs/
    ├── .env                        # Environment variables (not tracked by Git)
    ├── docker-compose.yml          # Service orchestration, networks, and volumes
    └── requirements/
        ├── mariadb/
        │   ├── Dockerfile
        │   ├── conf/               # MariaDB server configuration (50-server.cnf)
        │   └── tools/              # Database & user initialization script
        ├── nginx/
        │   ├── Dockerfile
        │   ├── conf/               # NGINX server block & TLS configuration
        │   └── tools/              # SSL certificate generation script
        └── wordpress/
            ├── Dockerfile
            ├── conf/               # PHP-FPM pool configuration (www.conf)
            └── tools/              # WP-CLI setup & database connection script
```

## 👤 Author

* **GitHub:** [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)
* **42 Intra:** `your_intra_login`

*Made with 🐳 at 42.*