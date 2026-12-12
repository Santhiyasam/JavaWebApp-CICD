
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }

    environment {
        APP_NAME = 'java-web-app'
        DEPLOY_HOST = '3.85.191.72'
        DEPLOY_USER = 'ubuntu'
        DEPLOY_DIR = '/home/ubuntu/javawebapp'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Java and Maven') {
            steps {
                bat 'java --version'
                bat 'mvn --version'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        stage('Verify JAR') {
            steps {
                bat '''
                    if not exist target\\java-web-app.jar (
                        echo JAR file not found
                        exit /b 1
                    )
                    dir target\\java-web-app.jar
                '''
            }
        }

        stage('Deploy to Cloud Server') {
            steps {
                sshagent(credentials: ['ec2-deploy-key']) {
                    bat '''
                        ssh -o StrictHostKeyChecking=yes %DEPLOY_USER%@%DEPLOY_HOST% "mkdir -p %DEPLOY_DIR%"

                        scp target/java-web-app.jar %DEPLOY_USER%@%DEPLOY_HOST%:%DEPLOY_DIR%/app.jar

                        ssh %DEPLOY_USER%@%DEPLOY_HOST% "sudo systemctl restart javawebapp"

                        ssh %DEPLOY_USER%@%DEPLOY_HOST% "sudo systemctl is-active --quiet javawebapp"

                        curl.exe --fail --retry 10 --retry-delay 3 http://%DEPLOY_HOST%:8080/api/health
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

