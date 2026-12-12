
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        APP_NAME = 'java-web-app'
        DEPLOY_HOST = '3.85.191.72'
        DEPLOY_USER = 'ubuntu'
        DEPLOY_DIR = '/home/ubuntu/javawebapp'
    }

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Check Java and Maven') {
            steps {
                sh 'java --version'
                sh 'mvn --version'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Java application using Maven'
                sh 'mvn -B clean verify'
            }
        }

        stage('Verify JAR') {
            steps {
                sh '''
                    set -e
                    echo "Checking generated JAR file..."
                    test -f "target/${APP_NAME}.jar"
                    ls -lh target/${APP_NAME}.jar
                '''
            }
        }

        stage('Deploy to Cloud Server') {
            steps {
                sshagent(credentials: ['ec2-deploy-key']) {
                    sh '''
                        set -e

                        mkdir -p ~/.ssh
                        chmod 700 ~/.ssh

                        ssh-keyscan -H "$DEPLOY_HOST" >> ~/.ssh/known_hosts

                        ssh "$DEPLOY_USER@$DEPLOY_HOST" \
                            "mkdir -p $DEPLOY_DIR"

                        scp "target/${APP_NAME}.jar" \
                            "$DEPLOY_USER@$DEPLOY_HOST:$DEPLOY_DIR/app.jar"

                        ssh "$DEPLOY_USER@$DEPLOY_HOST" \
                            "sudo systemctl restart javawebapp"

                        ssh "$DEPLOY_USER@$DEPLOY_HOST" \
                            "sudo systemctl is-active --quiet javawebapp"

                        echo "Application deployed successfully"

                        curl --fail --retry 10 --retry-delay 3 \
                            "http://$DEPLOY_HOST:8080/api/health"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Console Output.'
        }
    }
}

