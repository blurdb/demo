# Empezamos desde la imagen oficial de MariaDB
FROM mariadb:latest

# Copiamos nuestra carpeta de scripts de inicialización al directorio especial
# dentro de la imagen. Docker se encargará de los permisos al copiar.
COPY ./init-db/ /docker-entrypoint-initdb.d/
