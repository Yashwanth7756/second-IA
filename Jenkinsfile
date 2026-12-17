
pipeline {
    agent any
    tools {
    maven 'Maven3'
}

    stages {

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=circle-square-app'
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t circle-square-app:latest .'
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER% --password-stdin
                        docker tag circle-square-app:latest %DOCKER_USER%/circle-square-app:latest
                        docker push %DOCKER_USER%/circle-square-app:latest
                    '''
                }
            }
        }
    }
}
