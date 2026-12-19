
pipeline {
    agent any

    stages {
        stage('Source Code Checkout') {
            steps {
                checkout scm
                echo 'Source code retrieved successfully.'
            }
        }

        stage('Build') {
            steps {
                bat 'if not exist index.html exit /b 1'
                bat 'if not exist style.css exit /b 1'
                bat 'if not exist script.js exit /b 1'
                echo 'Build completed successfully.'
            }
        }

        stage('Testing') {
            steps {
                echo 'Web application files checked successfully.'
            }
        }

        stage('Quality Check') {
            steps {
                bat 'findstr /i /c:"<html" index.html'
                echo 'Quality check completed.'
            }
        }

        stage('Packaging') {
            steps {
                bat 'powershell -Command "Compress-Archive -Path index.html,style.css,script.js -DestinationPath webapp.zip -Force"'
                echo 'Application packaged successfully.'
            }
        }

        stage('Deployment') {
            steps {
                bat 'if not exist C:\\JenkinsDeploy mkdir C:\\JenkinsDeploy'
                bat 'copy /Y index.html C:\\JenkinsDeploy\\'
                bat 'copy /Y style.css C:\\JenkinsDeploy\\'
                bat 'copy /Y script.js C:\\JenkinsDeploy\\'
                echo 'Application deployed successfully.'
            }
        }
    }
}
