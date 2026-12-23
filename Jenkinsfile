pipeline {
    //This is pre-build section
    agent {
        node{
            label 'AGENT-1'
        }
    }
    environment {
        COURSE = "jenkins"
    }
    options {
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds() 
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')

        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')

        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Toggle this value')

        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')

        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    }
    //This is build Section
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building.."
                        echo $COURSE
                        env
                        sleep 10
                    """
                } 
            }
        }
        stage('Test') {
            steps {
                echo "hello ${params.PERSON}"
                echo 'Testing..'
                echo "Hello ${params.PERSON}"
                echo "Biography: ${params.BIOGRAPHY}"
                echo "Toggle: ${params.TOGGLE}"
                echo "Choice: ${params.CHOICE}"
                echo "Password: ${params.PASSWORD}"
            }
        }
        stage('Deploy') {
            // input {
            //     message "Should we continue???"
            //     ok "Yes, we should."
            //     submitter "alice,bob"
            //     parameters {
            //         string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
            //     }
            // }
            when {
                expression { "$params.DEPLOY" == "false" }
            }
            steps {
                echo "Hello, ${PERSON}, nice to meet you."
                echo 'Deploying....'
            }

        }
    }
    //This is post-build Section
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