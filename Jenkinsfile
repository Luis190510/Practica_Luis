pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('1. Checkout desde Git') {
            steps {
                checkout scm

                sh '''
                    echo "Último commit descargado:"
                    git log -1 --oneline
                '''
            }
        }

        stage('2. docker compose down') {
            steps {
                sh '''
                    echo "Deteniendo despliegue anterior..."
                    docker compose down --remove-orphans || true
                '''
            }
        }

        stage('3. docker compose up -d') {
            steps {
                sh '''
                    set -eu

                    echo "Comprobando el archivo .env..."
                    test -f .env

                    echo "Validando docker-compose.yml..."
                    docker compose config > /dev/null

                    echo "Levantando WordPress y MySQL..."
                    docker compose up -d
                '''
            }
        }

        stage('4. docker ps y verificación') {
            steps {
                sh '''
                    set -eu

                    set -a
                    . ./.env
                    set +a

                    DB_ID="$(docker compose ps -q db)"
                    WORDPRESS_ID="$(docker compose ps -q wordpress)"

                    test -n "$DB_ID"
                    test -n "$WORDPRESS_ID"

                    echo "Esperando que MySQL esté bien..."

                    for i in $(seq 1 30); do
                        DB_STATUS="$(docker inspect -f '{{.State.Health.Status}}' "$DB_ID" 2>/dev/null || true)"

                        if [ "$DB_STATUS" = "healthy" ]; then
                            echo "MySQL está bien ."
                            break
                        fi

                        echo "Intento $i: MySQL todavía no está listo."
                        sleep 2
                    done

                    test "$(docker inspect -f '{{.State.Health.Status}}' "$DB_ID")" = "healthy"
                    test "$(docker inspect -f '{{.State.Status}}' "$WORDPRESS_ID")" = "running"

                    echo "Contenedores desplegados:"
                    docker ps --filter "name=${COMPOSE_PROJECT_NAME}"

                    echo "Verificando la red:"
                    docker network inspect "$NETWORK_NAME" > /dev/null
                    echo "Red encontrada: $NETWORK_NAME"

                    echo "Verificando los volúmenes:"
                    docker volume inspect \
                        "$MYSQL_VOLUME_NAME" \
                        "$WORDPRESS_VOLUME_NAME" > /dev/null

                    echo "Volúmenes encontrados:"
                    echo "$MYSQL_VOLUME_NAME"
                    echo "$WORDPRESS_VOLUME_NAME"
                '''
            }
        }
    }

    post {
        success {
            echo 'Despliegue completado correctamente.'
            echo 'WordPress está disponible en http://localhost:8080'
        }

        failure {
            echo 'El despliegue presentó un error.'

            sh '''
                docker compose ps || true
                docker compose logs --no-color --tail=100 || true
            '''
        }

        always {
            echo 'Pipeline de practica_luis finalizado.'
        }
    }
}