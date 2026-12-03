pipeline {
    agent any

    environment {
        IMAGE_NAME = 'gla-raja'
        DEPLOYMENT_NAME = 'gla-portal-deployment'
        CONTAINER_NAME = 'gla-portal'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub.'
            }
        }

        stage('Build and Test') {
            steps {
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    grep -qi '<html' index.html
                    echo "GLA Student Portal source checks passed."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'sudo docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Load Image into Minikube') {
            steps {
                sh '''
                    sudo -u ec2-user -H bash -lc "minikube image load ${IMAGE_NAME}:${BUILD_NUMBER}"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    sudo -u ec2-user -H bash -lc "kubectl set image deployment/${DEPLOYMENT_NAME} ${CONTAINER_NAME}=${IMAGE_NAME}:${BUILD_NUMBER} && kubectl rollout status deployment/${DEPLOYMENT_NAME} --timeout=120s"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: GLA Student Portal deployed to Kubernetes.'
        }
        failure {
            echo 'FAILED: Check the stage logs above.'
        }
    }
}
