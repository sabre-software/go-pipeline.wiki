1. **Update and Secure the Server:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo ufw allow OpenSSH
   sudo ufw allow 22
   sudo ufw allow 80
   sudo ufw allow 443
   sudo ufw enable # enable in the end to avoid disrupting your current ssh session
   ```

2. **Install Required Tools:**
TODO: Review instructions
https://docs.docker.com/engine/install/ubuntu/
https://docs.docker.com/engine/install/linux-postinstall/
   - **Docker and Docker Compose:**
     ```bash
     sudo apt install -y docker.io
     sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
     sudo chmod +x /usr/local/bin/docker-compose
     sudo systemctl enable docker
     sudo usermod -aG docker $USER
     ```

   - **NGINX for Reverse Proxy and TLS Termination:**
     ```bash
     sudo apt install -y nginx
     ```

   - **Certbot for SSL:**
     ```bash
     sudo apt install -y certbot python3-certbot-nginx
     ```

---

### **2. Application Deployment on Subdomains**
- **NGINX Configuration:**
  Create separate configurations for your subdomains:
  ```nginx
  server {
      server_name app1.mydomain.com;
      location / {
          proxy_pass http://localhost:8081;
      }
  }
  server {
      server_name app2.mydomain.com;
      location / {
          proxy_pass http://localhost:8082;
      }
  }
  ```

- Enable and restart NGINX:
  ```bash
  sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/
  sudo nginx -t
  sudo systemctl restart nginx
  ```

- **Obtain SSL Certificates:**
  ```bash
  sudo certbot --nginx -d app1.mydomain.com -d app2.mydomain.com
  ```

---

### **3. Containerized Applications**
For each application:
- Build a `Dockerfile` and expose it on unique ports:
  ```Dockerfile
  FROM node:18-alpine
  WORKDIR /app
  COPY . .
  RUN npm install
  EXPOSE 8080
  CMD ["npm", "start"]
  ```

- Use `docker-compose.yml` for multi-service setups:
  ```yaml
  version: '3.8'
  services:
    app1:
      image: app1:latest
      container_name: app1
      ports:
        - "8081:8080"
    app2:
      image: app2:latest
      container_name: app2
      ports:
        - "8082:8080"
  ```

---

### **4. CI/CD Integration**
#### **4.1 GitHub Actions**
Add a `.github/workflows/deploy.yml`:
```yaml
name: Deploy App

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout Code
      uses: actions/checkout@v3

    - name: Build and Push Docker Image
      run: |
        docker build -t mydockerhubusername/app:latest .
        docker tag mydockerhubusername/app:latest
        docker push mydockerhubusername/app:latest

    - name: Deploy via SSH
      run: ssh -i ${{ secrets.SSH_KEY }} user@your-server \
        "docker-compose pull && docker-compose up -d"
```

#### **4.2 Jenkins**
Run Jenkins in a Docker container:
```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
Create a pipeline with the same steps as the GitHub Actions workflow.

---

### **5. DNS and Domain Management**
- Point your domains/subdomains to the server's IP using **A Records**.
- Update NGINX for routing as shown above.