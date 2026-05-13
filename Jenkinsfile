
pipeline {
    agent any

    environment {
        PROJECT_ID = 'cloudeagle-project'
        IMAGE_NAME = 'sync-service'
        REGISTRY = 'gcr.io'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Static Code Analysis') {
            steps {
                echo 'Running SonarQube scan'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Running security scan'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t $REGISTRY/$PROJECT_ID/$IMAGE_NAME:$BUILD_NUMBER .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                docker push $REGISTRY/$PROJECT_ID/$IMAGE_NAME:$BUILD_NUMBER
                '''
            }
        }

        stage('Deploy QA') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to QA'
            }
        }

        stage('Deploy Staging') {
            when {
                branch 'staging'
            }
            steps {
                echo 'Deploying to Staging'
            }
        }

        stage('Production Approval') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Approve Production Deployment?'
            }
        }

        stage('Deploy Production') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to Production'
            }
        }

        stage('Smoke Tests') {
            steps {
                echo 'Running Smoke Tests'
            }
        }
    }

    post {
        failure {
            echo 'Deployment failed. Initiating rollback...'
        }

        success {
            echo 'Deployment successful.'
        }
    }
}
