pipeline{
    agent any

    environment{
        CONTAINER_NAME = "nestjs-app"
        IMAGE_NAME = "nesths-image"
        EMAIL = "p.abbaskhan09@gmail.com"
        PORT = "3000"
    }
    stages{
        stage('clone repo'){
            steps{
                git branch: 'main', url:'https://github.com/AbbasKhanP/cicds'
            }
        }
        stage('Build Docker Image'){
            steps{
                sh 'docker build -t $IMAGE_NAME .'
            }
        }
         stage('Stop & Remove Previous Container'){
            steps{
                sh '''
                docker stop $CONTAINER_NAME ||
                true
                docker rm $CONTAINER_NAME || true
                '''
                
            }
        }
         stage('Docker Container Run'){
            steps{
                sh '''
                docker run -d -p ${PORT}:${port}
                --name $CONTAINER_NAME $IMAGE_NAME
                '''
                
            }
        }
              stage('Send Email Notification'){
            steps{
              EMAILTEXT(
                subject:"NestJS App Deployed
                Successfully on EC2",
                body:"Your Nest JS app Is Deployed,
                http://16.179.196.104:${PORT}/",
                to: "${EMAIL}"
              )
            }
        }
        
    }
}