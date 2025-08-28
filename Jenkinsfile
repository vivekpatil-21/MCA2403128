pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "🔨 Building project..."
                echo "Simulating: mvn clean package"
            }
        }
        stage('Test') {
            steps {
                echo "🧪 Running tests..."
                echo "Simulating: mvn test"
            }
        }
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "🚀 Deploying project from main branch..."
            }
        }
    }
}