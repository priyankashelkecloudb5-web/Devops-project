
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
                dir('app') {
                    sh 'docker build -t devops-project:${BUILD_NUMBER} .'
                }
            }
        }
stage('Build Docker Image') {
    steps {
        sh 'docker build -t devops-project:${BUILD_NUMBER} -f Dockerfile app'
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
