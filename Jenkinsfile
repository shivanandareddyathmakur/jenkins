pipeline {
    agent {
        node{
            label 'AGENT-1'
        }
    }
    environment {
        COURSE = "jenkins"
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building.."
                        echo $COURSE
                        env
                    """
                } 
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
    post {
        always {
            cleanWs()
        }
        success {
            echo 'i will run if success'
        }
        failure {
            echo 'i will run if failure'
        }
    }
}