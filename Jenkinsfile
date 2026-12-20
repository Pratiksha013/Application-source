
pipeline {
    agent any

    stages {
        stage('Checkout Application') {
            steps {
                checkout scm
            }
        }

        stage('Checkout Evaluation Script') {
            steps {
                dir('evaluation-script') {
                    git branch: 'main',
                        url: 'https://github.com/Pratiksha013/evaluation-script.git'
                }
            }
        }

        stage('Evaluate Application') {
            steps {
                bat 'python evaluation-script\\evaluate.py .'
            }
        }

        stage('Show Evaluation Report') {
            steps {
                bat 'type evaluation-script\\evaluation-report.txt'
            }
        }
    }
}
