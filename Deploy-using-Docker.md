# Steps to deploy (Non Swarm mode)
1.  `docker run -d -p 8000:8000 --env-file .env yogesh8177/heroes-web-prod:380`

> Note: Make sure you have your .env file in current directory

# Docker swarm

1. `docker stack deploy --compose-file docker-compose-prod.yml heroesApp`
1. `docker stack services heroesApp`
1. `docker stack rm heroesApp`
1. `docker service update --image yogesh8177/heroes-web-prod:510 heroesApp_web`

> Note: find the prod docker-compose file in branch production/docker