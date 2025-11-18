pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/stormingrakesh45/automatecicd'
            }
        }

        stage('Build') {
            steps {
                echo "Nothing to build (HTML/CSS/JS project)…"
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo "Deploying files to Nginx /var/www/html/..."

                sh """
                sudo rm -rf /var/www/html/*
                sudo cp -r * /var/www/html/
                """
            }
        }
    }
}
