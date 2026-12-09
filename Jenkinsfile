tools {
    jdk "java21"
    maven "maven3"
}

stages {
    stage("Cleanup Workspace") {
        steps {
            cleanWs()
        }
    }

    stage("Checkout from SCM") {
        steps {
            git branch: 'main',
                credentialsId: 'github',
                url: 'https://github.com/OM0126/register-app'
        }
    }

    stage("Build Application") {
        steps {
            sh "java -version"
            sh "mvn -version"
            sh "mvn clean package"
        }
    }

    stage("Test Application") {
        steps {
            sh "mvn test"
        }
    }
}

post {
    success {
        echo 'Build and Test Successful!'
    }

    failure {
        echo 'Build or Test Failed!'
    }

    always {
        echo 'Jenkins Pipeline Execution Completed.'
    }
}
