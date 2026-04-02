pipeline {
    agent any
 
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
 
        stage('Build and Test') {
            steps {
                sh '/opt/homebrew/bin/mvn clean test'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
                }
            }
        }

        stage('Deploy Simulation') {
            steps {
                sh 'mkdir -p staging'
                sh 'cp target/*.jar staging/ 2>/dev/null || echo "No jar found, skipping copy"'
                sh 'echo "Deploy simulation complete"'
                sh 'ls -l staging || echo "Staging directory is empty"'
            }
        }
    }
}