pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Deploy') {
            steps {
                sh 'cp -r site/. /deploy/'
            }
        }
    }
}
