pipeline {
    agent any

    environment {
        COMPOSE_FILE = 'docker-compose.yml'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Spring Boot Backend') {
            steps {
                dir('springboot-backend') {
                    bat '''
                        mvn clean package -DskipTests
                    '''
                }
            }
        }

        stage('Install Frontend Dependencies & Build') {
            steps {
                dir('my-app') {
                    withEnv([
                        'MONGO_URL=mongodb://localhost:27017/dummy',
                        'ACCESS_TOKEN=dev-access-token',
                        'REFRESH_TOKEN=dev-refresh-token'
                    ]) {
                        bat '''
                            call npm ci
                            call npm run build
                        '''
                    }
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                bat '''
                    docker-compose build
                '''
            }
        }

        stage('Run Containers') {
            steps {
                bat '''
                    docker-compose down
                    docker-compose up -d
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Something went wrong during the pipeline."
        }
    }
}
