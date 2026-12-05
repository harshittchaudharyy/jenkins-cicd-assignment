
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully!'
            }
        }

        stage('Build') {
            steps {
                bat '''
                echo Starting Build...
                echo Jenkins CI/CD Build Successful!
                '''
		echo 'Testing automatic Pipeline trigger from GitHub!'
            }
        }

        stage('Test') {
            steps {
                bat '''
                echo Running Tests...
                if exist README.md (
                    echo README file found. Test Passed!
                ) else (
                    echo README file missing. Test Failed!
                    exit /b 1
                )
                '''
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                echo Starting Deployment...
                echo Application deployment simulated successfully!
                '''
            }
        }
    }
}
