pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Student Portal'
                sh 'test -f index.html'
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Student Portal'
                sh 'grep -q "Student Portal" index.html'
                echo 'Test Passed'
            }
        }
    }
}
