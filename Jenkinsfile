
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "anil-demo-app"
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python311\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Test Python Installation') {
            steps {
                bat '''
                    "%PYTHON%" --version
                '''
            }
        }

        stage('3. Application Build & Test') {
            steps {
                bat '''
                    "%PYTHON%" -m py_compile app.py
                '''
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '''
                    docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .
                '''
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat '''
                    docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                    docker push %REGISTRY%/%IMAGE_NAME%:latest
                '''
            }
        }
    }
}

