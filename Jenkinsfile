
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t aws-devops-web:latest .'
            }
        }

        stage('Test Docker Image') {
            steps {
                sh 'docker image inspect aws-devops-web:latest'
                echo 'Docker image created successfully'
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                sh '''
                    docker rm -f devops-web || true
                    docker run -d \
                    --name devops-web \
                    --restart unless-stopped \
                    -p 80:80 \
                    aws-devops-web:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 3
                    curl -f http://localhost/
                '''
                echo 'Application deployed successfully!'
            }
        }
    }
}
