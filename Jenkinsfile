pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/stormingrakesh45/automatecicd'
      }
    }

    stage('Deploy to EC2') {
      steps {
        sshagent(['ec2-ssh-key']) {
          // remove old files on server, copy new files
          sh """
            ssh -o StrictHostKeyChecking=no ubuntu@52.91.154.113 'rm -rf /var/www/html/stormpegasus/*'
            scp -o StrictHostKeyChecking=no -r * ubuntu@52.91.154.113:/home/ubuntu/deploy_tmp/
            ssh -o StrictHostKeyChecking=no ubuntu@52.91.154.113 'sudo cp -r /home/ubuntu/deploy_tmp/* /var/www/html/stormpegasus/ && sudo chown -R www-data:www-data /var/www/html/stormpegasus || true'
            ssh -o StrictHostKeyChecking=no ubuntu@52.91.154.113 'rm -rf /home/ubuntu/deploy_tmp'
          """
        }
      }
    }
  }
}
