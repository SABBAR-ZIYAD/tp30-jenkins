pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvnw.cmd clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                bat 'docker build -t tp30-point-of-sale POV-JAVA'
            }
        }

        stage('Run') {
            steps {
                bat 'docker rm -f tp30-point-of-sale 2>NUL || exit /B 0'
                bat 'docker run --name tp30-point-of-sale -d -p 8585:8282 tp30-point-of-sale'
            }
        }
    }
}
