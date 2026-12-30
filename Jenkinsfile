pipeline {
    agent {
        label 'fresh-agent'
       }

    stages {
       stage('Build') {
            steps {
              echo 'Building Java application using Maven'

             sh 'mvn clean compile'
    }
}
        

       stage('Test') {
    steps {
        echo 'Running unit tests'
        sh 'mvn test'
    }
}

        stage('Deploy') {
            steps {
                echo 'Starting Deploy Stage'
                sh 'sleep 60'
            }
        }
    }
}
