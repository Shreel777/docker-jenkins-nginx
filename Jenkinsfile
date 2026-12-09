pipeline {
    agent any

    options {
        skipDefaultCheckout true
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Nginx Docker image'
                sh 'docker build -t jenkins-nginx:v1 .'
            }
        }
    }
}
