pipeline {
    agent any

    tools {
        terraform 'terraform-latest'
    }
    
    stages {
        stage('Init') {
            steps {
                dir('terraform') {
                    sh 'terraform version'
                    sh 'terraform init -input=false'
                }
            }
        }
    }
}
