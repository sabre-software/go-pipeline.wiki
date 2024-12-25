Here’s how you can create a `docker-compose.yml` file that combines Jenkins and your containerized application in a single configuration, ensuring automation and portability. This setup will allow you to replicate the environment on similar cloud servers with minimal manual steps.

---

### **docker-compose.yml**

```yaml
version: '3.8'

services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    networks:
      - app_network
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      JENKINS_ADMIN_ID: admin
      JENKINS_ADMIN_PASSWORD: admin123
    restart: unless-stopped

  app:
    image: mydockerhubusername/app:latest # Replace with your application image
    container_name: app
    networks:
      - app_network
    ports:
      - "8081:8080"
    environment:
      - NODE_ENV=production
    depends_on:
      - jenkins
    restart: unless-stopped

  nginx:
    image: nginx:latest
    container_name: nginx
    networks:
      - app_network
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./certs:/etc/letsencrypt
    depends_on:
      - jenkins
      - app
    restart: unless-stopped

networks:
  app_network:
    driver: bridge

volumes:
  jenkins_home:
```

---

### **Supporting Files and Automation**

#### 1. **NGINX Configuration**
Create a directory structure and files for NGINX:
```bash
mkdir -p nginx/conf.d certs
```

In `nginx/conf.d/default.conf`, configure your reverse proxy:
```nginx
server {
    server_name jenkins.mydomain.com;

    location / {
        proxy_pass http://jenkins:8080;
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

#### 2. **Automate SSL with Certbot**
Add an initialization script to automate SSL certificate generation:
```bash
cat <<EOF > init-letsencrypt.sh
#!/bin/bash

domains=(jenkins.mydomain.com app.mydomain.com)
rsa_key_size=4096
data_path="./certs"
email="your-email@example.com" # Replace with your email
staging=0 # Set to 1 if you're testing your setup to avoid hitting request limits

if [ ! -e "$data_path/conf/options-ssl-nginx.conf" ]; then
  mkdir -p "$data_path/conf"
  curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot-nginx/certbot-nginx/configurations/options-ssl-nginx.conf > "$data_path/conf/options-ssl-nginx.conf"
  curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot-nginx/certbot-nginx/configurations/ssl-dhparams.pem > "$data_path/conf/ssl-dhparams.pem"
fi

docker-compose down
docker run --rm \
  -v "$data_path/conf:/etc/letsencrypt" \
  -v "$data_path/www:/var/www/html" \
  certbot/certbot certonly \
  --webroot --webroot-path /var/www/html \
  --email "$email" --agree-tos --no-eff-email \
  -d "${domains[@]}"

docker-compose up -d
EOF

chmod +x init-letsencrypt.sh
```

---

### **Steps to Deploy**

1. **Prepare Environment**
   - Clone or copy the `docker-compose.yml` and supporting files to the server.
   - Set up your domain's DNS to point to the server.

2. **Run Initialization Script**
   Run the script to generate SSL certificates:
   ```bash
   ./init-letsencrypt.sh
   ```

3. **Start All Services**
   Start the services with:
   ```bash
   docker-compose up -d
   ```

---

### **Replication Steps**
To replicate this setup on another server:
1. Copy all files (`docker-compose.yml`, `nginx/conf.d`, `certs`, and `init-letsencrypt.sh`) to the new server.
2. Update any necessary environment variables (e.g., domain names, emails).
3. Execute `./init-letsencrypt.sh` and `docker-compose up -d`.

---

This approach ensures that the configuration is portable and automated, requiring minimal effort to deploy on similar cloud servers. Let me know if you need further enhancements!