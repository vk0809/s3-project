pipeline {
    agent any
    stages {
        stage  ('clone code') {
            steps {
                git 'https://github.com/vk0809/s3-project.git'
            }
        }
        stage ('Build Image') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }
        stage ('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 flask-app'
            }
        }
        stage ('Upload to S3') {
            steps {
                sh 'zip -r app.zip .'
                sh 'aws s3 cp app.zip s3://s3-project-for-kunal/${BUILD_NUMBER}.zip'
            }
        }
    }
}
