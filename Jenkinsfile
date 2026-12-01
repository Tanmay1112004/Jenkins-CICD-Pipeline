pipeline {
    agent any

    stages {

        stage('Check Docker') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Pull Nginx Image') {
            steps {
                sh 'docker pull nginx:latest'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f jenkins-nginx || true'
            }
        }

        stage('Deploy Nginx') {
            steps {
                sh '''
                docker run -d \
                --name jenkins-nginx \
                --restart unless-stopped \
                -p 8081:80 \
                nginx:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                docker ps
                curl -f http://localhost:8081
                '''
            }
        }
    }

    post {
        success {
            echo 'Nginx deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
