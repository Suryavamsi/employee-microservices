pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'Java-17'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Employee Service') {
            steps {
                dir('employee-service') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Test Employee Service') {
            steps {
                dir('employee-service') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit 'employee-service/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker-compose build'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker-compose up -d'
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed! Sending notification...'
        }
        success {
            echo 'Pipeline succeeded! Services deployed.'
        }
    }
}