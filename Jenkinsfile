pipeline {
    agent any

    environment {
        PYTHONUNBUFFERED = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '1. Checking out source code...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo '2. Installing testing tools...'
                sh 'python3 -m pip install pytest'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo '3. Running unit tests...'
                sh 'python3 -m pytest'
            }
        }

        stage('Execute Application') {
            steps {
                echo '4. Running Python application...'
                sh 'python3 hello.py'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'SUCCESS: All tests passed and application executed!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check console output.'
        }
    }
}
