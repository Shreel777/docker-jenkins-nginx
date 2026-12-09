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
                sh 'docker build -t jenkins-nginx:${BUILD_NUMBER} .'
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
                        docker tag jenkins-nginx:${BUILD_NUMBER} $DOCKER_USER/jenkins-nginx:${BUILD_NUMBER}
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_USER/jenkins-nginx:${BUILD_NUMBER}
                        docker logout
                    '''
                }
            }
        }

       stage('Deploy Nginx') {
      steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            sh '''
                docker pull $DOCKER_USER/jenkins-nginx:${BUILD_NUMBER}

                docker stop nginx-deployed || true
                docker rm nginx-deployed || true

                docker run -d \
                    --name nginx-deployed \
                    -p 8087:80 \
                    $DOCKER_USER/jenkins-nginx:${BUILD_NUMBER}
             '''
     }  

     }
     }

    }
}
