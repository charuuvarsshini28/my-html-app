pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Build Successful"'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                mkdir -p deploy
                cp index.html deploy/
                cp style.css deploy/
                cp script.js deploy/
                '''
            }
        }
    }
}