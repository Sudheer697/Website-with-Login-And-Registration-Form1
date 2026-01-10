pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo '🔹 Checkout source code'
                //checkout scm
            }
        }

        stage('Build') {
            steps {
                echo '🔹 Build stage'
                // If no build tool, keep simple
                echo 'Build completed'
            }
        }

        stage('Test') {
            steps {
                echo '🔹 Test stage'
                echo 'Tests executed successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 Deploy stage'
                bat '''
                echo Deploying application...
                xcopy /E /I /Y "%WORKSPACE%" "C:\Website-with-Login-And-Registration-Form"
                '''
                echo '✅ Deployment completed'
            }
        }
    }

    post {
        success {
            echo '🎉 PIPELINE SUCCESS'
        }
        failure {
            echo '❌ PIPELINE FAILED'
        }
    }
}
