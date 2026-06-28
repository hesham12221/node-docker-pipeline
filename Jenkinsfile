
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nodejs-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d --name nodejs-container -p 3000:3000 nodejs-app'
            }
        }
    }
}








\








