pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        git 'https://github.com/Mayankgoyal02/devops-ci-cd-pipeline.git'
      }
    }

    stage('Build') {
      steps {
        sh 'mvn clean package'
      }
    }

    stage('SonarQube Analysis') {
      steps {
        sh 'mvn sonar:sonar'
      }
    }

    stage('Publish to Nexus') {
      steps {
        sh '''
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
