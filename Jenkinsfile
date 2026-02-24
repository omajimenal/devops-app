    pipeline {
    agent any

    environment {
        IMAGE_NAME = "devops-app"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Load to Kind') {
            steps {
                sh 'kind load docker-image $IMAGE_NAME:$IMAGE_TAG --name devops-bootcamp'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/devops-app \
                app=$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }
}