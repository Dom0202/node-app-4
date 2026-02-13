pipeline {
    agent {
        docker {
            image 'node:18'
            args '-u root'
        }
    }

    stages {
        stage('Checkout'){ steps{ checkout scm } }
        stage('Install & Test'){
            steps{
                sh 'npm install'
                sh 'npm test'
            }
        }
    }
}