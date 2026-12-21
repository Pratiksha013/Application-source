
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
        bat 'if exist evaluation-script rmdir /s /q evaluation-script'
        bat '"C:\\Program Files\\Git\\cmd\\git.exe" clone --branch main https://github.com/Pratiksha013/evaluation-script.git evaluation-script'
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
