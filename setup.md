# DevSecOps Pipeline Setup: Jenkins and SonarQube

Repo: <https://github.com/cjchika/Tier-3-DevSecOps> (branch `dev`)

## 1. Server requirements

- Ubuntu EC2 instance, **8 GB RAM or more** (Jenkins and SonarQube on one host)
- **30 GB EBS volume or larger**
- IAM instance profile with `AmazonSSMManagedInstanceCore` (for Session Manager)

| Port | Service | Source |
|---|---|---|
| 8080 | Jenkins | My IP |
| 9000 | SonarQube | My IP |
| 3000 | Application (Nginx) | My IP |

No SSH rule is needed when using Session Manager.

## 2. Jenkins

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre wget

sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open `http://<public-ip>:8080`, enter the password, install the suggested plugins and create an admin user.

## 3. Docker and SonarQube

```bash
sudo apt install -y docker.io

# Required by SonarQube's search engine
echo "vm.max_map_count=524288" | sudo tee /etc/sysctl.d/99-sonarqube.conf
sudo sysctl --system

sudo docker run -d --name sonar --restart unless-stopped -p 9000:9000 \
  -v sonar_data:/opt/sonarqube/data \
  -v sonar_logs:/opt/sonarqube/logs \
  -v sonar_extensions:/opt/sonarqube/extensions \
  sonarqube:community
```

Open `http://<public-ip>:9000`, log in with `admin` / `admin` and change the password.

> If you already have a `sonar` container, don't recreate it without backing it up. A new container won't pick up its data automatically.

Let Jenkins use Docker and Compose (the `docker` group is effectively root access):

```bash
sudo apt install -y docker-compose-v2
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

## 4. Scanning tools

### Gitleaks

```bash
cd /tmp
VERSION=8.30.1
ARCH=$([ "$(uname -m)" = "aarch64" ] && echo arm64 || echo x64)
BASE=https://github.com/gitleaks/gitleaks/releases/download/v$VERSION
wget $BASE/gitleaks_${VERSION}_linux_${ARCH}.tar.gz
wget $BASE/gitleaks_${VERSION}_checksums.txt
sha256sum -c --ignore-missing gitleaks_${VERSION}_checksums.txt && \
  tar -xzf gitleaks_${VERSION}_linux_${ARCH}.tar.gz gitleaks && \
  sudo install -m 755 gitleaks /usr/local/bin/gitleaks
```

### Trivy

```bash
sudo apt install -y gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
  gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | \
  sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt update
sudo apt install -y trivy
```

## 5. Jenkins configuration

**Plugins** (Manage Jenkins → Plugins): `NodeJS`, `SonarQube Scanner`, `Docker Pipeline`, `Pipeline: Stage View` (optional).

**Token:** in SonarQube, go to My Account → Security and generate a token. In Jenkins, add it under Manage Jenkins → Credentials as **Secret text** with ID `sonar-scanner`.

**Other credentials:**

| ID | Kind | Contents |
|---|---|---|
| `docker-cred` | Username with password | Docker Hub username and access token |
| `app-env` | Secret file | The variables below |

```dotenv
MYSQL_ROOT_PASSWORD=<strong-password>
JWT_SECRET=<long-random-string>
```

If the MySQL volume already exists, changing `MYSQL_ROOT_PASSWORD` here won't change the database password. Run `ALTER USER` in MySQL first.

**Tools** (Manage Jenkins → Tools):

| Type | Name | Setting |
|---|---|---|
| NodeJS | `nodejs26` | Install automatically, 26.x |
| SonarQube Scanner | `sonar-scanner` | Install automatically |

**Server** (Manage Jenkins → System → SonarQube servers):

- Name: `sonar`
- URL: `http://<private-ip>:9000`
- Token: `sonar-scanner`

**Webhook** (SonarQube → Administration → Configuration → Webhooks):

```
http://<jenkins-private-ip>:8080/sonarqube-webhook/
```

## 6. Application files

### `api/Dockerfile`

```dockerfile
FROM node:26-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 5000
CMD ["node", "app.js"]
```

### `client/Dockerfile`

```dockerfile
FROM node:26-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY default.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Add a `.dockerignore` to both `api/` and `client/`:

```
node_modules
build
.env
.env.*
```

### `client/default.conf`

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

In `client/src/axios.js`, use a relative URL: `baseURL: process.env.REACT_APP_API || ''`. Leave `REACT_APP_API` empty.

### `docker-compose.yml`

```yaml
services:
  mysql:
    image: mysql:8
    container_name: mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: crud_app
    volumes:
      - mysql-data:/var/lib/mysql
      - ./mysql-init:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  backend:
    build: ./api
    image: cjchika/backend-tier:latest
    container_name: backend-api
    restart: unless-stopped
    environment:
      DB_HOST: mysql
      DB_USER: root
      DB_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      DB_NAME: crud_app
      JWT_SECRET: ${JWT_SECRET}
      RESET_ADMIN_PASS: 'false' # 'true' only when you need an admin reset
    depends_on:
      mysql:
        condition: service_healthy

  frontend:
    build: ./client
    image: cjchika/frontend-tier:latest
    container_name: frontend-react
    restart: unless-stopped
    ports:
      - "3000:80"
    depends_on:
      - backend

volumes:
  mysql-data:
```

### `mysql-init/init.sql`

Runs only when the MySQL data volume is empty.

```sql
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('admin', 'viewer') NOT NULL DEFAULT 'viewer',
  is_active TINYINT(1) DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 7. Pipeline

```groovy
pipeline {
    agent any

    tools {
        nodejs 'nodejs26'
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {
        stage('Check Node') {
            steps { sh 'node -v && npm -v' }
        }

        stage('Git Checkout') {
            steps {
                git branch: 'dev', url: 'https://github.com/cjchika/Tier-3-DevSecOps.git'
            }
        }

        stage('GitLeaks Scan') {
            steps {
                sh 'gitleaks dir ./client --redact --exit-code 1'
                sh 'gitleaks dir ./api --redact --exit-code 1'
            }
        }

        stage('Frontend Build') {
            steps {
                dir('client') {
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        stage('Backend Build') {
            steps {
                dir('api') {
                    sh 'find . -name "*.js" -not -path "*/node_modules/*" -print0 | xargs -0 -n1 node --check'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=NodeJS-Project -Dsonar.projectKey=NodeJS-Project'
                }
            }
        }

        stage('Quality Gate Check') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    // Set to true to stop the build when the gate fails
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonar-scanner'
                }
            }
        }

        stage('Trivy FS Scan') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    sh 'trivy fs --scanners vuln --skip-dirs "**/node_modules" --format table -o fs-report.txt .'
                }
            }
        }

        stage('Build, Scan and Push Backend') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: '') {
                    dir('api') {
                        sh 'docker build -t cjchika/backend-tier:latest .'
                        sh 'trivy image --format table -o backend-image-report.txt cjchika/backend-tier:latest'
                        sh 'docker push cjchika/backend-tier:latest'
                    }
                }
            }
        }

        stage('Build, Scan and Push Frontend') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: '') {
                    dir('client') {
                        sh 'docker build -t cjchika/frontend-tier:latest .'
                        sh 'trivy image --format table -o frontend-image-report.txt cjchika/frontend-tier:latest'
                        sh 'docker push cjchika/frontend-tier:latest'
                    }
                }
            }
        }

        stage('Deploy with Compose') {
            steps {
                withCredentials([file(credentialsId: 'app-env', variable: 'ENV_FILE')]) {
                    // --no-build deploys the images that were scanned
                    sh 'docker compose --env-file "$ENV_FILE" up -d --no-build'
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '**/*-report.txt', allowEmptyArchive: true
        }
    }
}
```

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `npm ci` says lock file is out of sync | Run `npm install` locally, commit and push `package-lock.json` |
| SonarQube task `FAILED`, watermark or disk errors | Free space or enlarge the EBS volume, then restart `sonar` |
| Disk enlarged but `df` unchanged | `sudo growpart /dev/xvda 1 && sudo resize2fs /dev/xvda1` (check device names with `lsblk`) |
| `SonarQube installation ... does not match` | Re-add the server with the name `sonar` |
| Jenkins won't start | `sudo journalctl -u jenkins -n 80 --no-pager` |
| Build waits for an executor | Check disk space and whether the node is offline |
| Login calls `localhost:5000` | Fix `baseURL`, then rebuild the frontend image |
| `ECONNREFUSED ...:3306` | Keep the MySQL healthcheck and `service_healthy` condition |
| `Table 'crud_app.users' doesn't exist` | Run `init.sql` against the existing database |
| `Permission denied` writing `mysql-init/` | `sudo chown -R jenkins:jenkins <workspace>/mysql-init` |