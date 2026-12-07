# TheraConnect !!

**Online therapy booking platform.** Book a video session with a physiotherapist, counsellor or psychologist from home: no travel, no waiting room.

TheraConnect is a **three-tier web application** (frontend, backend, database) packaged with **Docker Compose** and deployed automatically on an **AWS EC2** server by a **Jenkins CI/CD pipeline** that pulls the code from **GitHub**.

---

## Table of Contents
1. [Features](#1-features)
2. [Architecture](#2-architecture)
3. [Tech Stack](#3-tech-stack)
4. [Project Structure](#4-project-structure)
5. [Run Locally](#5-run-locally)
6. [AWS Setup (EC2 and IAM)](#6-aws-setup-ec2-and-iam)
7. [Jenkins Setup](#7-jenkins-setup)
8. [CI/CD Pipeline Stages](#8-cicd-pipeline-stages)
9. [Verifying the Deployment](#9-verifying-the-deployment)
10. [Security Notes](#10-security-notes)
11. [Troubleshooting](#11-troubleshooting)
12. [Future Improvements](#12-future-improvements)

---

## 1. Features
- Browse therapists in three categories: **Physiotherapy**, **Counselling** and **Psychology**
- Filter the list with one click (All / Physiotherapy / Counselling / Psychology)
- Each therapist card shows name, category, specialisation, years of experience, languages spoken, a short description and the fee per 50-minute session
- **Book session** button for every therapist
- Live status banner showing **"Server and database connected"**, which confirms all three tiers are communicating
- Responsive layout that works on desktop and mobile

## 2. Architecture

## Architecture

```mermaid
flowchart TD
    Dev["Developer<br/>uploads theraconnect.zip"] --> GH["GitHub<br/>Theraconnect repo (main)"]
    GH --> Jenkins

    subgraph EC2["AWS EC2 instance (Ubuntu) - open ports 22, 80, 8000, 8080"]
        Secret["Jenkins secret<br/>theraconnect-db-password"] --> Jenkins["Jenkins<br/>7-stage pipeline"]
        Jenkins -->|build and deploy| DC

        subgraph DC["Docker Compose"]
            FE["Frontend container<br/>Nginx, port 80"] --> BE["Backend container<br/>Python API"]
            BE --> DB[("Database container<br/>MySQL, data volume")]
        end
    end

    User["User browser<br/>http://EC2-public-IP"] --> FE

    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef ci fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef app fill:#E1F5EE,stroke:#0F6E56,color:#085041
    class Dev,GH,User ext
    class Jenkins,Secret ci
    class FE,BE,DB app
```

```

| Tier | Container role | Responsibility |
|------|----------------|----------------|
| **Presentation** | Nginx serving `index.html`, `app.js`, `style.css` | User interface, filtering, booking form |
| **Application** | Python backend (`app.py`) | Handles API requests, reads and writes data, reports health |
| **Data** | MySQL | Stores therapists and bookings; `db/init.sql` creates the schema and seed data on first start |

All three containers run on one Docker network created by Docker Compose, so the backend reaches the database by service name and only the frontend is exposed to the internet.

**Delivery flow:**

```
Developer ─► GitHub ─► Jenkins (on EC2) ─► Docker Compose ─► Live app on EC2 public IP
```

## 3. Tech Stack

| Area | Technology |
|------|------------|
| Frontend | HTML5, CSS3, JavaScript, Nginx |
| Backend | Python |
| Database | MySQL |
| Containers | Docker, Docker Compose |
| CI/CD | Jenkins (Declarative Pipeline) |
| Source control | Git, GitHub |
| Cloud | AWS EC2 (Ubuntu), AWS IAM, Security Groups |

## 4. Project Structure

```
theraconnect/
├── frontend/
│   ├── Dockerfile          # Nginx image with the static site
│   ├── nginx.conf          # Serves the site and proxies API calls
│   ├── index.html          # Page structure
│   ├── app.js              # Therapist list, filters, booking logic
│   └── style.css           # Styling
├── backend/
│   ├── Dockerfile          # Python image for the API
│   ├── app.py              # API application
│   └── requirements.txt    # Python dependencies
├── db/
│   └── init.sql            # Tables and seed data
├── docker-compose.yml      # Defines the three services
├── Jenkinsfile             # CI/CD pipeline definition
├── .gitignore
└── README.md
```

The repository root holds `theraconnect.zip`, which the pipeline extracts into `extracted/theraconnect` before building.

## 5. Run Locally

**Requirements:** Docker and Docker Compose v2.

```bash
git clone https://github.com/sahildeshmukh26/Theraconnect.git
cd Theraconnect
unzip theraconnect.zip
cd theraconnect

export DB_PASSWORD='choose-a-strong-password'
docker compose up -d --build
```

Open **http://localhost**. The status banner should read "Server and database connected".

Useful commands:
```bash
docker compose ps            # container status
docker compose logs -f       # live logs
docker compose down          # stop
docker compose down -v       # stop and delete database data
```

## 6. AWS Setup (EC2 and IAM)

### 6.1 IAM
- Sign in with an **IAM user**, not the root account
- Grant only the permissions needed to launch and manage EC2 and security groups
- Enable MFA on the account

### 6.2 Launch the EC2 instance
1. Open **EC2 → Launch instance**
2. AMI: **Ubuntu Server (LTS)**
3. Instance type: `t2.micro` or `t3.small` (the small type is more comfortable for Jenkins plus Docker)
4. Create or select a key pair
5. Attach the security group below
6. Launch, then connect with **EC2 Instance Connect** or SSH

### 6.3 Security group (inbound rules)

| Type | Port | Purpose |
|------|------|---------|
| SSH | 22 | Server access |
| HTTP | 80 | TheraConnect web app |
| Custom TCP | 8000 | Backend / application port |
| Custom TCP | 8080 | Jenkins web interface |

> For anything beyond a demo, restrict ports 22 and 8080 to your own IP instead of `0.0.0.0/0`.

### 6.4 Install required software on the server
```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 openjdk-17-jre git unzip curl
sudo systemctl enable --now docker
```
Install Jenkins with the official Debian/Ubuntu repository instructions from jenkins.io, then give Jenkins access to Docker:
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

## 7. Jenkins Setup

1. Open `http://<EC2-PUBLIC-IP>:8080` and unlock Jenkins with the initial admin password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
2. Install the suggested plugins and create the admin user.
3. **Store the database password as a secret:**
   - Manage Jenkins → Credentials → System → Global credentials → **Add Credentials**
   - Kind: **Secret text**
   - Secret: your database password
   - ID: `theraconnect-db-password`
   - Description: `Theraconnect MySQL Database Password`
4. **Create the job:** New Item → name `theraconnect` → **Pipeline**.
5. Under Pipeline, choose **Pipeline script** and paste the contents of the `Jenkinsfile`, or choose **Pipeline script from SCM** and point it at the GitHub repository.
6. Click **Build Now**.

## 8. CI/CD Pipeline Stages

| # | Stage | What it does |
|---|-------|--------------|
| 1 | **Git Checkout** | Clones the `main` branch from GitHub |
| 2 | **Extract ZIP** | Confirms `theraconnect.zip` exists, then unzips it into `extracted/` |
| 3 | **Validate Project** | Checks that every required folder and file is present (frontend, backend, db, Dockerfiles, `docker-compose.yml`) |
| 4 | **Docker Check** | Verifies Docker, Docker Compose and the Docker daemon are available to Jenkins |
| 5 | **Build Docker Images** | Runs `docker compose build` with the DB password injected from the Jenkins secret |
| 6 | **Deploy Containers** | Stops the previous stack and starts the new one with `docker compose up -d` |
| 7 | **Health Check** | Polls `http://localhost/` up to 30 times (5 seconds apart); on failure prints container status and logs and fails the build |

Pipeline options: timestamps in the log and `disableConcurrentBuilds` so two deployments never run at once.

## 9. Verifying the Deployment

- **Jenkins:** the Stage View shows every stage green
- **Server:** `docker compose ps` lists three running containers (frontend, backend, db)
- **Browser:** open `http://<EC2-PUBLIC-IP>`; the therapist list loads and the banner says "Server and database connected"

## 10. Security Notes
- The database password is stored as a **Jenkins secret** and injected at build time with `withCredentials`, so it is not written in the code, and Jenkins masks it in logs
- Never commit passwords or `.env` files to GitHub (`.gitignore` is included)
- The database container is not published to the internet; only the frontend port is
- Use an IAM user with limited permissions and enable MFA
- Restrict SSH and Jenkins ports to trusted IP addresses in production

## 11. Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `permission denied ... docker.sock` | `jenkins` user not in the `docker` group | `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins` |
| `docker: 'compose' is not a command` | Compose v2 missing | `sudo apt install -y docker-compose-v2` |
| `ERROR: theraconnect.zip not found` | ZIP is not in the repo root | Upload `theraconnect.zip` to the root of the `main` branch |
| Validate stage fails | ZIP folder structure differs | The ZIP must contain a top-level `theraconnect/` folder with frontend, backend and db inside |
| Health check fails | Database still starting | Wait a minute, then run `docker compose logs` |
| New DB password not applied | MySQL keeps the password from first start | `docker compose down -v`, then rebuild |
| App not opening in browser | Port 80 closed | Add the HTTP rule to the security group |
| Jenkins page not opening | Port 8080 closed | Add the Custom TCP 8080 rule |

## 12. Future Improvements
- Real video sessions (WebRTC) and chat
- User accounts, login and payments
- HTTPS with a domain name and a load balancer
- Webhook trigger so every GitHub push deploys automatically
- Push images to a registry and use AWS RDS for the database

---

**Author:** Sahil Deshmukh, GitHub: [sahildeshmukh26](https://github.com/sahildeshmukh26)
