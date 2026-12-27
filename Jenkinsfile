pipeline {
agent any

stages {

  stage('Checkout') {
    steps {
      checkout scm
    }
  }

  stage('Test') {
    steps {
      sh 'pip3 install flask pytest'
      sh 'pytest'
    }
  }

  stage('Build') {
    steps {
      sh 'docker build -t myapp:latest .'
    }
  }

  stage('Push to DockerHub') {
    steps {
      withCredentials([usernamePassword(
        credentialsId: 'dockerhub',
        usernameVariable: 'U',
        passwordVariable: 'P'
      )]) {
        sh 'echo "$P" | docker login -u "$U" --password-stdin'
        sh 'docker tag myapp:latest $U/myapp:latest'
        sh 'docker push $U/myapp:latest'
      }
    }
  }

  stage('Deploy to EC2') {
    steps {
      sh 'ansible-playbook -i ansible/inventory.ini ansible/deploy.yml'
    }
  }

}
}
