
pipeline {

    agent {
    docker {
        image 'python-docker-agent:latest'
        args '-u root:root -v /var/run/docker.sock:/var/run/docker.sock'
      }
    }

    options {
        timestamps()
    }

    environment {
        DOCKER_IMAGE = 'dima261102/vice-city-api'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out application source code...'
                checkout scm
            }
        }

        stage('Verify Tools') {
            steps {
                sh '''
                    python --version
                    docker --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python -m pip install --no-cache-dir -r requirements.txt
                '''
            }
        }

        stage('Run Automated Tests') {
            steps {
                sh '''
                    python -m pip install pytest
                    python -m pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t $DOCKER_IMAGE:$BUILD_NUMBER \
                      -t $DOCKER_IMAGE:latest .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKERHUB_TOKEN" | docker login \
                          -u "$DOCKERHUB_USER" --password-stdin

                        docker push $DOCKER_IMAGE:$BUILD_NUMBER
                        docker push $DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Approval for Deployment') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }

            steps {
                input(
                    message: "Approve deployment of build ${BUILD_NUMBER} to EC2?",
                    ok: 'Approve Deployment'
                )
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying application to EC2...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKERHUB_TOKEN" | docker login \
                          -u "$DOCKERHUB_USER" --password-stdin

                        docker pull $DOCKER_IMAGE:$BUILD_NUMBER

                        docker stop vice-city-api || true
                        docker rm vice-city-api || true

                        docker run -d \
                          --name vice-city-api \
                          --restart unless-stopped \
                          -p 8000:8000 \
                          -v vice-city-data:/app/data \
                          $DOCKER_IMAGE:$BUILD_NUMBER

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Continuous Delivery pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
