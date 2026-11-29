// Jenkinsfile - Declarative Pipeline
pipeline {
    agent any // run on any available agent

    stages {
        stage('Checkout') {
            steps {
                checkout scm // pull code from the SCM configured in the job
                echo 'Code checked out from GitHub successfully.'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                // real build command, e.g. npm install / mvn clean compile
                sh 'echo "Build step placeholder"'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "Test step placeholder"' // e.g. npm test / mvn test
            }
        }
    }
    post {
        always  { echo 'Pipeline finished.' }
        success { echo 'Pipeline succeeded!' }
        failure { echo 'Pipeline failed.' }
    }
}
