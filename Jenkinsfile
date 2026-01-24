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
                sh '''
                cd app
                mvn deploy \
                -DaltDeploymentRepository=nexus::default::http://nexus:8081/repository/maven-releases/
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }
    }
}
