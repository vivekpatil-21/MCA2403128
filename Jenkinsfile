pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "Building project..."
                sh 'mvn clean package'
            }
        }
        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'mvn test'
            }
        }
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying from main branch..."
            }
        }
    }
}
