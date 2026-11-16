#Biolink/Biogame/Friends or foes/Creatures game/Creatures link/Creature chaos


## Quick Links

* [Getting Started](#getting-started)
* [[Architecture|Architecture]]
* [Development Environment](#development-environment)
* [API Documentation](./API.md)

---

## Getting Started
# Running Eliopeli with Docker

# Running Eliopeli with Docker

## 1. Install Docker

Install [[Docker and Docker Compose](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/).

Optionally, add your user to the `docker` group by following the [[post-installation instructions](https://docs.docker.com/engine/install/linux-postinstall/)](https://docs.docker.com/engine/install/linux-postinstall/). This allows you to run Docker commands without `sudo`.

## 2. Clone the repository

Clone the repository using Git:

```bash
git clone https://github.com/Elioiden-vuorovaikutussuhteet/Elioiden-vuorovaikutuspeli.git
```

Navigate to the cloned repository directory:

```bash
cd Elioiden-vuorovaikutuspeli
```

## 3. Configure the admin password

Optionally, change the admin password in `compose.yml`. The default password is `admin`.

## 4. Start the application

Open a terminal in the repository directory and run:

```bash
docker compose up
```

This builds and starts the three containers:

- **eliopeli** – The frontend application.
- **server** – The backend server.
- **db** – The database.

## 5. Access the application

Once the containers have started, Eliopeli is available at:

- **Application:** [http://localhost:5173/](http://localhost:5173)
- **Admin panel:** [http://localhost:5173/login](http://localhost:5173/login)

To stop the containers, press `Ctrl + C` in the terminal.

## 6. Rebuilding the containers

Changes to the source code are automatically detected and applied, so you usually do not need to restart the containers during development.

However, not all changes are applied automatically. In these cases, you can force the containers to rebuild when starting them:

```bash
docker compose up --build -V
```

## 7. Resetting the database

To completely reset the database, remove the Docker volumes by running:

```bash
docker compose down -v
```

**Warning:** This removes the database volume and permanently deletes the stored database data.

## 8. Checking the database contents

You can inspect the database configuration data using `curl` and `jq`:

```bash
curl -s http://localhost:3000/api/configs/ | jq
```

Make sure both `curl` and `jq` are installed on your system.