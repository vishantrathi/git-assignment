
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
                echo 'Checkout completed successfully'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting Build Stage'
                echo 'Building the application...'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'
                bat 'if exist README.md (echo README.md found) else (exit /b 1)'
                echo 'All tests passed successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Deploy Stage'
                echo 'Deploying application...'
                echo 'Deployment demonstration completed'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
