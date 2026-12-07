
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Java application using Maven'
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t jenkins-demo:latest .'
            }
        }

        stage('Deploy to Docker') {
            steps {
                echo 'Deploying application container'

                sh '''
                    docker rm -f jenkins-demo || true

                    docker run -d \
                    --name jenkins-demo \
                    -p 8081:8080 \
                    jenkins-demo:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}

