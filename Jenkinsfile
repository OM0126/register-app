stage('Cleanup Workspace') {
    cleanWs()
}

stage('Checkout from SCM') {
    git branch: 'main',
        credentialsId: 'github',
        url: 'https://github.com/OM0126/register-app'
}

stage('Tool Install') {
    def jdkHome = tool 'java21'
    def mavenHome = tool 'maven3'

    env.JAVA_HOME = jdkHome
    env.PATH = "${jdkHome}/bin:${mavenHome}/bin:${env.PATH}"

    sh 'java -version'
    sh 'mvn -version'
}

stage('Build Application') {
    sh 'mvn clean package'
}

stage('Test Application') {
    sh 'mvn test'
}

stage('Pipeline Status') {
    echo 'Build and Test Completed Successfully!'
}
