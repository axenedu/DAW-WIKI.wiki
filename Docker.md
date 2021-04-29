# Comandos útiles Docker y Docker-compose

## docker

### Parar todos los contenedores  
$>`docker stop `docker ps -a -q`


## docker-compose

### Eliminar los contenedores  
$>`docker-compose rm -s`

### Arrancar contenedores específicos en segundo plano  
$>`docker-compose up -d [container-tag]`

### Conectar a al cliente mysql de una contenedor mysql
$>`docker-compose exec [container-tag] mysql -u[user] -p [database]`
