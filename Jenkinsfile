pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/shettysinchana/java1.git'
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
