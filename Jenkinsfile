pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-cicd-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    docker rm -f ci-test || true
                    docker run -d --name ci-test -p 8081:80 ${IMAGE_NAME}:${BUILD_NUMBER}
                    sleep 5
                    curl -f http://localhost:8081
                '''
            }
        }
    }

    post {
        always {
            sh 'docker rm -f ci-test || true'
        }
    }
}
