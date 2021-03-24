# Setup the repository on EC2
1. `git clone https://github.com/yogesh8177/feed-search.git`
1. `git checkout production/docker`
1. `touch .env-web`
1. `touch .env-voting` 

# Steps to deploy (Non Swarm mode)
1.  `docker run -d -p 8000:8000 --env-file .env-web yogesh8177/heroes-web-prod:380`

> Note: Make sure you have your .env file in current directory

# Docker swarm

1. `docker stack deploy --compose-file docker-compose-prod.yml heroesApp`
1. `docker stack services heroesApp`
1. `docker stack rm heroesApp`
1. `docker service update --image yogesh8177/heroes-web-prod:510 heroesApp_web`

> Note: find the prod docker-compose file in branch production/docker

# Nginx config for using cloudfront -> EC2

```
user  nginx;

worker_processes  auto;

events {
  worker_connections   1000;
}

http {
    # Configuration specific to HTTP and affecting all virtual servers  

    server {
        # configuration of HTTP virtual server 1
        listen 80;
        server_name api.thesuperheroes.in;

        location ~ /fetch-vote* {
            proxy_pass http://voting-service:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }

        location ~ /cast-vote* {
            proxy_pass http://voting-service:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }

        location / {
            proxy_pass http://web:8000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    } 
}

```
> Note: Create nginx/nginx.conf in the `production/docker` branch.