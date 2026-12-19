pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                dir('POV-JAVA') {
                    sh 'chmod +x mvnw && ./mvnw clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                sh 'docker build -t tp30-point-of-sale POV-JAVA'
            }
        }

        stage('Run') {
            steps {
                sh 'docker rm -f tp30-point-of-sale || true'
                sh 'docker run --name tp30-point-of-sale -d -p 8585:8282 tp30-point-of-sale'
            }
        }
    }
}
