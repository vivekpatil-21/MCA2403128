pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "🔨 Starting Build..."
                sleep 3
                echo "📦 Packaging done."
            }
        }
        stage('Test') {
            steps {
                echo "🧪 Running Unit Tests..."
                sleep 3
                echo "✅ All tests passed."
            }
        }
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "🚀 Deploying project..."
                sleep 3
                echo "🎉 Deployment successful!"
            }
        }
    }
}