pipeline {
    agent any

    stages {
        stage('Clone repo') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ahmedyasser002/Medco-BlockChain.git',
                    credentialsId: 'github'
            }
        }

        stage('List files') {
            steps {
                sh 'ls -la'
            }
        }
    }
}
