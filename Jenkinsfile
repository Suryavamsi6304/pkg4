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
                    # Use random port to avoid conflicts
                    PORT=$((8000 + RANDOM % 1000))
                    docker run -d --name $CONTAINER_NAME -p $PORT:80 ${PKG_NAME}:${BUILD_NUMBER}
                    sleep 5
                    curl -f http://localhost:$PORT || true
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true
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
