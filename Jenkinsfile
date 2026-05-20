pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'fetching code from git'
            }
        }

        stage('Compile Java') {
            steps {
                sh 'javac Main.java'
            }
        }

        stage('Run Java') {
            steps {
                sh 'java Main'
            }
        }
    }
}
