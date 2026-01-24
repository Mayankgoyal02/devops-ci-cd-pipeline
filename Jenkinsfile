pipeline {
    agent any

    tools {
        maven 'maven-3'
    }

    stages {
        stage('Build') {
            steps {
                sh 'cd app && mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh 'cd app && mvn sonar:sonar'
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                    cd app
                    mvn deploy \
                    -DaltDeploymentRepository=nexus::http://nexus:8081/repository/maven-releases/ \
                    -Dnexus.username=$NEXUS_USER \
                    -Dnexus.password=$NEXUS_PASS
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }
    }
}
