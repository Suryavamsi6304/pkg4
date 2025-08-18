pipeline {
    agent any

    environment {
        PKG_NAME = "${env.JOB_NAME.split('-')[0]}"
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
                    # Run container in background
                    docker run -d --name test-${PKG_NAME}-${BUILD_NUMBER} -p 8080:80 ${PKG_NAME}:${BUILD_NUMBER}
                    
                    # Wait for nginx to start
                    sleep 5

                    # Test by curling the index page
                    curl -f http://localhost:8080

                    # Stop and remove container
                    docker stop test-${PKG_NAME}-${BUILD_NUMBER}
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
