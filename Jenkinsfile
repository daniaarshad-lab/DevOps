// pipeline {
//     agent { label 'ec2' }  // Runs entirely on your EC2-2 agent

//     environment {
//         REPO_URL = 'https://github.com/Wahaj1224/mern-ecommerce-k8s.git'
//         BRANCH = 'main'
//         GIT_CREDENTIALS = '7523e6d4-4fdd-4e53-bf96-e45f59603f69' // Your Jenkins GitHub token ID
//     }

//     options {
//         // Keep only last 10 builds
//         buildDiscarder(logRotator(numToKeepStr: '10'))
//         // Timeout if build takes longer than 60 minutes
//         timeout(time: 60, unit: 'MINUTES')
//     }

//     stages {
//         stage('Checkout Repository') {
//             steps {
//                 echo "Checking out branch '${BRANCH}' from GitHub..."
//                 git branch: "${BRANCH}",
//                     url: "${REPO_URL}",
//                     credentialsId: "${GIT_CREDENTIALS}"
//             }
//         }

//         stage('Build Docker Images') {
//             steps {
//                 echo 'Building Docker images on EC2-2...'
//                 sh '''
//                     docker build -t frontend:latest ./frontend
//                     docker build -t backend:latest ./backend
//                     docker build -t admin:latest ./admin
//                 '''
//             }
//         }

//         stage('Deploy to Kubernetes') {
//             steps {
//                 echo 'Deploying to Kubernetes...'
//                 sh 'kubectl apply -f ./k8s'
//             }
//         }
//     }

//     post {
//         success {
//             echo '✅ Build and deployment completed successfully!'
//         }
//         failure {
//             echo '❌ Build or deployment failed! Check console output.'
//         }
//     }
// }




pipeline {
    agent { label 'ec2' }

    environment {
        REPO_URL = 'https://github.com/Wahaj1224/mern-ecommerce-k8s.git'
        BRANCH = 'main'
        GIT_CREDENTIALS = '7523e6d4-4fdd-4e53-bf96-e45f59603f69'
        DOCKER_CREDENTIALS_ID = 'docker-hub-cred'
        DOCKER_USERNAME = 'wahajyasin' // Docker Hub username
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 60, unit: 'MINUTES')
    }

    stages {
        stage('Checkout Repository') {
            steps {
                git branch: "${BRANCH}",
                    url: "${REPO_URL}",
                    credentialsId: "${GIT_CREDENTIALS}"
            }
        }

        stage('Set Image Tag') {
            steps {
                script {
                    IMAGE_TAG = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    echo "Using image tag: ${IMAGE_TAG}"
                }
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDENTIALS_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh """
                    docker build -t ${DOCKER_USERNAME}/frontend:${IMAGE_TAG} ./frontend
                    docker build -t ${DOCKER_USERNAME}/backend:${IMAGE_TAG} ./backend
                    docker build -t ${DOCKER_USERNAME}/admin:${IMAGE_TAG} ./admin
                """
            }
        }

        stage('Push Images to Registry') {
            steps {
                sh """
                    docker tag ${DOCKER_USERNAME}/frontend:${IMAGE_TAG} ${DOCKER_USERNAME}/frontend:latest
                    docker tag ${DOCKER_USERNAME}/backend:${IMAGE_TAG} ${DOCKER_USERNAME}/backend:latest
                    docker tag ${DOCKER_USERNAME}/admin:${IMAGE_TAG} ${DOCKER_USERNAME}/admin:latest

                    docker push ${DOCKER_USERNAME}/frontend:${IMAGE_TAG}
                    docker push ${DOCKER_USERNAME}/backend:${IMAGE_TAG}
                    docker push ${DOCKER_USERNAME}/admin:${IMAGE_TAG}
                    docker push ${DOCKER_USERNAME}/frontend:latest
                    docker push ${DOCKER_USERNAME}/backend:latest
                    docker push ${DOCKER_USERNAME}/admin:latest
                """
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh """
                    kubectl set image deployment/frontend frontend=${DOCKER_USERNAME}/frontend:${IMAGE_TAG} --record
                    kubectl set image deployment/backend backend=${DOCKER_USERNAME}/backend:${IMAGE_TAG} --record
                    kubectl set image deployment/admin admin=${DOCKER_USERNAME}/admin:${IMAGE_TAG} --record
                """
            }
        }
    }

    post {
        success { echo '✅ Build and deployment completed successfully!' }
        failure { echo '❌ Build or deployment failed! Check console output.' }
    }
}
