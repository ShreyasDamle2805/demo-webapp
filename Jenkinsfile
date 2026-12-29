pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Deploy') {
            steps {
                sh '/home/shreyas/Desktop/deploy-demo.sh target/demo-webapp.war'
            }
        }
    }
}
