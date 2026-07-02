pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        echo 'Кодът е изтеглен от Git.'
      }
    }
    stage('Build') {
      steps {
        sh '''
          sudo apt-get update -y
          sudo apt-get install -y apache2
          sudo systemctl enable --now apache2
        '''
      }
    }
    stage('Deploy') {
      steps {
        sh 'sudo cp -R index.html /var/www/html/'
      }
    }
  }
}
