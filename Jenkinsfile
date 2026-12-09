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

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        set +x
                        docker tag jenkins-nginx:v1 $DOCKER_USER/jenkins-nginx:v1
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_USER/jenkins-nginx:v1
                        docker logout
                    '''
                }
            }
        }

       stage('Deploy Nginx') {
       steps {
          sh '''
            docker pull shreel1928/jenkins-nginx:v1

            docker stop nginx-deployed || true
            docker rm nginx-deployed || true

            docker run -d \
                --name nginx-deployed \
                -p 8087:80 \
                shreel1928/jenkins-nginx:v1
        '''
    }
}
    }
}
