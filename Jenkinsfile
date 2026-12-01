pipeline {
    agent any

    stages {
        stage('Check Docker Version') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Pull Docker Image') {
            steps {
                sh 'docker pull nginx:latest'
            }
        }

        stage('List Docker Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}
