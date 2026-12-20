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
                echo '2. Creating a virtual environment and installing test tools...'
                sh '''
                    python3 -m venv venv
                    venv/bin/python -m pip install --upgrade pip
                    venv/bin/python -m pip install pytest
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo '3. Running unit tests...'
                sh '''
                    venv/bin/python -m pytest
                '''
            }
        }

        stage('Execute Application') {
            steps {
                echo '4. Running Python application...'
                sh '''
                    venv/bin/python hello.py
                '''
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
queue('python-hello-world-pipeline')
