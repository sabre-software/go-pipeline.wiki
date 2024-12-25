### **1. Prepare a Docker Network**
Create a dedicated Docker network for Jenkins and other applications to allow communication between them:
```bash
docker network create jenkins-network
```

---

### **2. Run Jenkins in a Docker Container**
Run the Jenkins container and mount volumes for persistence:
```bash
docker run -d \
  --name jenkins \
  --network jenkins-network \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

#### Explanation:
- `--network jenkins-network`: Connects the Jenkins container to the Docker network.
- `-p 8080:8080`: Exposes Jenkins' web interface on port 8080.
- `-p 50000:50000`: Exposes the Jenkins agent communication port.
- `-v jenkins_home:/var/jenkins_home`: Ensures data persistence across container restarts.
- `-v /var/run/docker.sock:/var/run/docker.sock`: Allows Jenkins to interact with the host Docker daemon (essential for building and deploying Dockerized applications).

---

### **3. Secure Jenkins with NGINX**
Set up NGINX as a reverse proxy with SSL termination for Jenkins:
- **NGINX Configuration:**
  ```nginx
  server {
      server_name jenkins.mydomain.com;

      location / {
          proxy_pass http://localhost:8080;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
      }

      listen 443 ssl; # managed by Certbot
      ssl_certificate /etc/letsencrypt/live/jenkins.mydomain.com/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/jenkins.mydomain.com/privkey.pem;
  }

  server {
      if ($host = jenkins.mydomain.com) {
          return 301 https://$host$request_uri;
      }

      listen 80;
      server_name jenkins.mydomain.com;
  }
  ```

- Reload NGINX:
  ```bash
  sudo nginx -t
  sudo systemctl reload nginx
  ```

- Obtain SSL Certificates:
  ```bash
  sudo certbot --nginx -d jenkins.mydomain.com
  ```

---

### **4. Configure Jenkins**
- Access Jenkins at `https://jenkins.mydomain.com`.
- Unlock Jenkins using the initial admin password:
  ```bash
  cat /var/lib/docker/volumes/jenkins_home/_data/secrets/initialAdminPassword
  ```

- Install recommended plugins and configure your first admin user.

---

### **5. Use Jenkins for CI/CD**
With Jenkins running in a container, it can orchestrate builds and deployments for other containerized applications on your server. Configure pipelines to interact with the same Docker network (`jenkins-network`) or connect to external resources as needed.

---

Would you like additional steps, such as setting up specific Jenkins pipelines or integrating it with GitHub, GitLab, or Bitbucket?