pipeline{
    
    agent any
    
    tools{
        maven 'mymaven'
    }
    
    stages{
        stage('Clone Repositories')
        {
            steps{
                git 'https://github.com/srisan78/project2.git'
            }
        }
        stage('Test the  Code')
        {
            steps{
                sh 'mvn test'
            }
        }
        
        stage('Build Code')
        {
            steps{
                sh 'mvn package'
            }
        }
        stage('Build Image')
        {
            steps{
                sh 'docker build -t myproject2:$BUILD_NUMBER .'
            }
        }
        
        stage('Push the Image to the dockerhub')
        {
            steps{
                
        withCredentials([string(credentialsId: 'DOCKER_HUB_PASWD', variable: 'DOCKER_HUB_PASWD')]) 
                {
               sh 'docker login -u sridhar76 -p ${DOCKER_HUB_PASWD} '
               }
                sh 'docker tag myproject2:$BUILD_NUMBER sridhar76/myproject2:$BUILD_NUMBER '
                sh 'docker push sridhar76/myproject2:$BUILD_NUMBER'
            }
        }
    }
}
