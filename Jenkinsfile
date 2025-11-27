pipeline {
    agent any

    environment {
        PYTHON_ENV = 'venv'
    }

    stages {
        stage('Setup') {
            steps {
                bat 'python -m venv %PYTHON_ENV%'
                
                // Install backend dependencies + pytest
                bat '%PYTHON_ENV%\\Scripts\\activate && pip install -r backend_main\\requirements.txt && pip install pytest'
            }
        }

        stage('Test Backend') {
            steps {
                // Run Unit Tests
                bat '%PYTHON_ENV%\\Scripts\\activate && pytest backend_main\\tests'
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    docker.build("backend-main:${env.BUILD_ID}", "./backend_main")
                    docker.build("frontend:${env.BUILD_ID}", ".")
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
