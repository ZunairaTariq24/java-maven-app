pipeline {
  agent any
  environment {
withCredentials([usernamePassword(credentialsId: 'Dockerhub-Credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
  echo "Docker Hub username: ${DOCKER_USER}"
  echo "Docker Hub password: ${DOCKER_PASS}"
}
}
  stages {
stage('Build') {
 steps {
  echo 'building the application...'
  echo "version: ${NEW_VERSION}"
   echo "Docker Hub credentials ${Dockerhub_Credentials_USR}"
echo "Docker Hub credentials ${Dockerhub_Credentials_PSW}"
}
  }

    stage('Test') {
  steps {
    echo 'testing the application...'
  }
}
    stage('Deploy') {
      steps { echo 'deploying the application...' }
    }
  }
  post {
  always { echo 'Pipeline finished' }
  success { echo 'Pipeline succeeded' }
  failure { echo 'Pipeline failed' }
}
}
