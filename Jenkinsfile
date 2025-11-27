pipeline {
    agent any

    environment {
        PYTHON_ENV = 'venv'
    }

    stages {
        stage('Setup') {
            steps {
                sh 'python3 -m venv ${PYTHON_ENV}'
                // Install dependencies for backend
                sh '. ${PYTHON_ENV}/bin/activate && pip install -r backend_main/requirements.txt && pip install pytest'
            }
        }

        stage('Test Backend') {
            steps {
                // Run Unit Tests
                sh '. ${PYTHON_ENV}/bin/activate && pytest backend_main/tests'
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
