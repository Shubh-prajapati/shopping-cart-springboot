pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out application source code...'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building and testing Spring Boot application...'
                sh 'mvn -B clean package'
            }
        }

        stage('Verify JAR') {
            steps {
                echo 'Verifying generated executable JAR...'

                sh '''
                    JAR_FILE=$(find target -maxdepth 1 -type f \
                        -name "*.jar" ! -name "*.jar.original" \
                        | head -n 1)

                    if [ -z "$JAR_FILE" ]; then
                        echo "ERROR: Executable JAR not found."
                        exit 1
                    fi

                    echo "Generated JAR: $JAR_FILE"
                    test -s "$JAR_FILE"
                    jar tf "$JAR_FILE" > /dev/null
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    excludes: '**/*.jar.original',
                    fingerprint: true
                )
            }
        }

        stage('Copy JAR to Staging') {
            steps {
                echo 'Copying JAR to deployment staging directory...'

                sh '''
                    JAR_FILE=$(find target -maxdepth 1 -type f \
                        -name "*.jar" ! -name "*.jar.original" \
                        | head -n 1)

                    test -n "$JAR_FILE"

                    install -m 0640 "$JAR_FILE" \
                        /var/lib/shopping-cart-deploy/app.jar

                    ls -lh /var/lib/shopping-cart-deploy/app.jar
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying application using deployment script...'

                sh '''
                    sudo -n /usr/local/sbin/deploy-shopping-cart
                '''
            }
        }

        stage('Health Check') {
            steps {
                echo 'Checking application health...'

                sh '''
                    curl --fail --silent --show-error \
                        http://127.0.0.1:8080/actuator/health
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Shopping Cart application deployed successfully!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check the stage logs.'
        }
    }
}
