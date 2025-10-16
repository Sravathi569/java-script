pipeline {
    agent { 
        label 'JAVA' 
        
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Git Checkout') {
            steps {
                git url: 'https://github.com/Sravathi569/spring-petclinic.git', branch: 'main'
            }
        }

        stage('Java Build') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '**/target/*.jar'
            junit '**/target/surefire-reports/*.xml'
        }
    }
}
