pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'selimsayehh/backend-app:latest'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest backend'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker tag backend-app:latest "$DOCKER_IMAGE"
                        docker push "$DOCKER_IMAGE"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network create app-network || true
                    docker rm -f mysql || true
                    docker run -d --name mysql --network app-network \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        mysql:8.0
                '''
            }
        }

        stage('Deploy Backend') {
            steps {
                sh '''
                    docker rm -f backend-app || true
                    docker pull "$DOCKER_IMAGE"
                    docker run -d --name backend-app \
                        --network app-network \
                        -p 8081:8080 \
                        "$DOCKER_IMAGE"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }
}
