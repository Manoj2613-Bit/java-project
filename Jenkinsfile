pipeline {
    agent {
        label 'fresh-agent'
       }

    stages {
       stage('Build') {
            steps {
              echo 'Building Java application using Maven'

             sh 'mvn clean package'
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
