
pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = 'YOUR_DOCKERHUB_USERNAME/shopping-cart'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building and testing Spring Boot application...'
                sh 'mvn -B clean verify'
            }
        }

        stage('Verify JAR') {
            steps {
                sh '''
                    JAR_FILE=$(find target -maxdepth 1 \
                      -type f -name "*.jar" \
                      ! -name "*.jar.original" | head -n 1)

                    if [ -z "$JAR_FILE" ]; then
                        echo "ERROR: Executable JAR not found"
                        exit 1
                    fi

                    echo "Verified JAR: $JAR_FILE"
                    test -s "$JAR_FILE"
                    jar tf "$JAR_FILE" > /dev/null
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                      -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Docker Image Verification') {
            steps {
                sh '''
                    docker image inspect \
                      ${DOCKER_IMAGE}:${IMAGE_TAG} > /dev/null

                    docker images ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    trivy image --exit-code 1 \
                      --severity CRITICAL \
                      ${DOCKER_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASSWORD" | \
                          docker login -u "$DOCKER_USER" \
                          --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deployment stage will be configured after registry and EC2 setup.'

                // We will add secure EC2 deployment here.
            }
        }

        stage('Health Check') {
            steps {
                echo 'Health check will be enabled after Docker deployment.'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
