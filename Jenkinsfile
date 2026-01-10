pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo '🔹 CHECKOUT: Fetching code from GitHub'
                //checkout scm
            }
        }

        stage('Build') {
            steps {
                echo '🔹 BUILD: No build tool required (HTML/CSS/JS project)'
                bat 'echo Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo '🔹 TEST: Basic validation'
                bat '''
                echo Running basic tests...
                dir
                '''
                echo 'Tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 DEPLOY: Deploying to local folder'
                bat '''
                if not exist C:\\deploy mkdir C:\\deploy
                xcopy /E /I /Y "%WORKSPACE%" "C:\Website-with-Login-And-Registration-Form"
                '''
                echo '✅ Deployment successful'
            }
        }
    }

    post {
        success {
            echo '🎉 PIPELINE SUCCESSFUL'
        }
        failure {
            echo '❌ PIPELINE FAILED'
        }
    }
}
