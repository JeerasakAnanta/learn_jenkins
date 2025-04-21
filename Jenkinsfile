pipeline {
    agent any  // Use any available agent

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // Replace with your build command
                sh 'make build' // Replace with appropriate build command
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Replace with your test command
                sh 'make test' // Replace with appropriate test command
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                // Replace with your deploy command
                sh 'make deploy' // Replace with appropriate deploy command
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please check the logs.'
        }
    }
}