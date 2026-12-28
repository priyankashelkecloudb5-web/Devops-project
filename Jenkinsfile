
pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-project:${BUILD_NUMBER} .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin

                        docker tag devops-project:${BUILD_NUMBER} "$DOCKERHUB_USER/devops-project:${BUILD_NUMBER}"
                        docker tag devops-project:${BUILD_NUMBER} "$DOCKERHUB_USER/devops-project:latest"

                        docker push "$DOCKERHUB_USER/devops-project:${BUILD_NUMBER}"
                        docker push "$DOCKERHUB_USER/devops-project:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f devops-app || true'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker run -d \
                    --name devops-app \
                    -p 8081:80 \
                    devops-project:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081'
                echo 'Application deployed successfully!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}
