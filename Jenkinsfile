
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-ci'
        IMAGE_TAG = 'v1'
        DOCKER_USER = 'saurabh7679'
    }

    stages {

        stage('Clone repo') {
            steps {
                sh 'rm -rf my-jenkins-ci-demo'
                sh 'echo Cloning a repo...'
                sh 'git clone https://github.com/saurabhnagare1993-design/my-jenkins-ci-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "--- Checking Docker Access ---"
                    id
                    whoami
                    groups
                    ls -l /var/run/docker.sock

                    echo "--- Building the Docker image ---"
                    cd my-jenkins-ci-demo
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -f Dockerfile .
                '''
            }
        }

        stage('Docker Login & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "--- Logging into Docker Hub ---"
                       echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                       echo "Docker Username: [$DOCKER_USERNAME]"
                        echo "--- Tagging and Pushing Image ---"
                        docker tag jenkins-ci:v1 "$DOCKER_USERNAME/jenkins-ci:v1"
                        docker push "$DOCKER_USERNAME/jenkins-ci:v1"
                        
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Docker image ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} pushed successfully!"
        }

        failure {
            echo "Build or push failed. Check logs above."
        }
    }
}
