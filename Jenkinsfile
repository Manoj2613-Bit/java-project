pipeline {
    agent {
        label 'fresh-agent'
    }

    stages {
        stage('Build') {
            steps {
              echo 'Starting Build Stage'
              sh 'whoami'
              sh 'hostname'
              sh 'pwd'
              sh 'java -version'
              sh 'mvn -version'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Deploy Stage'
            }
        }
    }
}
