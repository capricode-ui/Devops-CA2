pipeline {
    agent any

    triggers {
        // Poll the repo every 2 minutes to detect merges (optional if webhook used)
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching latest code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Installing dependencies...'
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running simple test...'
                // a basic test to ensure Flask runs
                sh 'python -m py_compile app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Simulating deployment...'
                // In real CI/CD, you'd deploy to a server/container
                sh 'echo "Deployment complete!"'
            }
        }
    }

    post {
        success {
            echo '✅ Build pipeline completed successfully!'
        }
        failure {
            echo '❌ Build failed!'
        }
    }
}
