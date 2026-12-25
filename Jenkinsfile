
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-ci'
        IMAGE_TAG  = 'v1'
        DOCKER_USER = 'saurabh7679'
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub Repository...'

                sh '''
                    rm -rf my-jenkins-ci-demo

                    git clone https://github.com/saurabhnagare1993-design/my-jenkins-ci-demo.git
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'

                sh '''
                    cd my-jenkins-ci-demo

                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -f Dockerfile .
                '''
            }
        }

        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        # Remove leading and trailing spaces
                        DOCKER_USERNAME=$(printf '%s' "$DOCKER_USERNAME" | xargs)

                        echo "Docker Username: [$DOCKER_USERNAME]"

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" \
                            --password-stdin

                        echo "Tagging Docker Image..."

                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                            "$DOCKER_USERNAME/${IMAGE_NAME}:${IMAGE_TAG}"

                        echo "Pushing Docker Image to Docker Hub..."

                        docker push "$DOCKER_USERNAME/${IMAGE_NAME}:${IMAGE_TAG}"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Docker image pushed to Docker Hub!"
            echo "Image: ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo "FAILED: Please check Jenkins Console Output."
        }

        always {
            echo "Jenkins Pipeline Execution Completed."
        }
    }
}
