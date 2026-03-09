pipeline {
    agent any

    environment {
        BUILD_NUMBER = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                sh 'docker --version'
                sh 'docker compose version'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t my-nginx:${BUILD_NUMBER} .'
                sh 'docker tag my-nginx:${BUILD_NUMBER} my-nginx:latest'
            }
        }

        stage('Deploy with Compose') {
            steps {
                sh 'docker compose down || true'
                sh 'BUILD_NUMBER=${BUILD_NUMBER} docker compose up -d --build'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
                sh 'curl -I http://localhost:8081 || true'
            }
        }
    }
}
