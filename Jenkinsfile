pipeline {
    agent any

    tools {
        terraform 'terraform-latest'
    }
    
    stages {
        stage('Init') {
            steps {
                sh 'terraform version'
                sh 'terraform init -input=false'
            }
        }
    }
}
