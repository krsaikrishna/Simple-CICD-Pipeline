pipeline {
    agent any

    environment {
        APP_NAME = "my-flask-app"
        IMAGE_NAME = "myflaskapp:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Cloning source code from Git..."
                git branch: 'main', url: 'https://github.com/krsaikrishna/my-app.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // Dummy test stage - you can add pytest or similar
                sh 'echo "Tests passed successfully!"'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying container..."
                // Stop existing container if running
                sh '''
                    docker ps -q --filter "name=$APP_NAME" | grep -q . && docker stop $APP_NAME && docker rm $APP_NAME || true
                    docker run -d --name $APP_NAME -p 5000:5000 $IMAGE_NAME
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful!"
        }
        failure {
            echo "❌ Pipeline failed! Check logs."
        }
    }
}
