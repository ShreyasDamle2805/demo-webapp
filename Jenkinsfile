pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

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

    post {
        always {
            echo "Pipeline finished for ${env.JOB_NAME} #${env.BUILD_NUMBER} (Status: ${currentBuild.currentResult})"
        }
        success {
            echo "SUCCESS: demo-webapp deployed and verified on Tomcat 8080 and 8082."
        }
        failure {
            echo "FAILURE: Build or deployment failed for #${env.BUILD_NUMBER}. Check console output; rollback handled by deploy-demo.sh if Deploy stage ran."
        }
    }
}
