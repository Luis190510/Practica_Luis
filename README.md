# Despliegue automatizado de WordPress con Docker y Jenkins

Proyecto académico que despliega WordPress y MySQL mediante Docker Compose y automatiza el proceso utilizando Jenkins.

## Servicios

- WordPress
- MySQL 8
- Jenkins
- Red personalizada de Docker
- Volúmenes persistentes

## Requisitos

- Docker Engine o Docker Desktop en modo de contenedores Linux
- Docker Compose
- Git
- Puertos 8080 y 8090 disponibles

## Ejecutar WordPress manualmente

Desde la raíz del proyecto:

```bash
docker compose up -d
```

Validar:

```bash
docker ps
docker network ls
docker volume ls
```

WordPress:

```text
http://localhost:8080
```

## Crear Jenkins

Entrar a la carpeta:

```bash
cd jenkins-setup
```

Construir y ejecutar Jenkins:

```bash
docker compose up -d --build
```

Jenkins:

```text
http://localhost:8090
```

Obtener la contraseña inicial:

```bash
docker exec jenkins-server cat /var/jenkins_home/secrets/initialAdminPassword
```

## Configurar el Pipeline

1. Crear un nuevo elemento de tipo Pipeline.
2. Seleccionar Pipeline script from SCM.
3. Seleccionar Git.
4. Introducir la dirección del repositorio.
5. Utilizar la rama `*/main`.
6. Indicar `Jenkinsfile` como Script Path.
7. Ejecutar Build Now.

## Reiniciar completamente WordPress

Este comando elimina también la base de datos y los archivos persistentes:

```bash
docker compose down -v
```