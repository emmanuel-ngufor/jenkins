pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                sh 'echo "Hello from Jenkins!"'
            }
        }

        stage('System Info') {
            steps {
                sh '''
                  echo "Running on:"
                  hostname
                  whoami
                  uname -a
                '''
            }
        }
    }
}
