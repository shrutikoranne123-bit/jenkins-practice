pipeline {
    agent any
    stages {
        stage('Greet') {
            steps {
                echo 'Namaste from Git Jenkinsfile'
            }
        }
        stage('Repo Files') {
            steps {
                sh 'ls -la'
            }
        }
        stage('Show Jenkinsfile') {
            steps {
                sh 'cat Jenkinsfile'
            }
        }
        stage('From Git') {
            steps {
                echo 'Ye stage Git se aaya'
                echo 'Jenkins UI se nahi'
            }
        }
    }
}

