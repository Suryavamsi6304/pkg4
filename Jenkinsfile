pipeline {
    agent any

    environment {
        // Replace '/' with '-' to make a valid Docker name
        PKG_NAME = "${env.JOB_NAME.split('-')[0].replaceAll('/', '-')}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ${PKG_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    CONTAINER_NAME=test-${PKG_NAME}-${BUILD_NUMBER}
                    docker run -d --name $CONTAINER_NAME -p 8080:80 ${PKG_NAME}:${BUILD_NUMBER}
                    sleep 5
                    curl -f http://localhost:8080
                    docker stop $CONTAINER_NAME
                    docker rm $CONTAINER_NAME
                '''
            }
        }

        stage('Push') {
            when { branch 'main' }
            steps {
                sh 'docker tag ${PKG_NAME}:${BUILD_NUMBER} ${PKG_NAME}:latest'
            }
        }
    }
}
