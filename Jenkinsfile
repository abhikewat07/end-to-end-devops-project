pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-website:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    docker rm -f devops-website-container || true
                    docker run -d --name devops-website-container -p 8080:80 devops-website:latest
                '''
            }
        }
      
    }
}
     
    
 
   
 

