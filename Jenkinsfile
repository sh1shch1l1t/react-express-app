pipeline {
    agent any
    environment{
        FRONT_IMAGE_NAME = 'sh1sh/react-express-app:frontend'
        BACK_IMAGE_NAME =   'sh1sh/react-express-app:backend'      
        FRONT_DOCKERFILE = 'Dockerfile.front'
        BACK_DOCKERFILE = 'server/Dockerfile.back'
        API_URL = 'http://backend-service:3001'
        K8S_BACKEND = 'server/Deployment.yaml'
        K8S_FRONTEND = 'Deployment.yaml'
    }
    stages{
        stage("Clone git repo"){
            steps{
                git 'link to git'
             }
        } 

        stage("Build images"){
            steps{
            sh "docker build --build-arg REACT_APP_API_URL=${API_URL} -t ${FRONT_IMAGE_NAME} -f ${FRONT_DOCKERFILE} ."
            sh "docker build -t ${BACK_IMAGE_NAME} -f ${BACK_DOCKERFILE} ."        
            }
        }
        stage("Push to Dockerhub"){
            steps{
            withCredentials([usernamePassword(credentialsId:'dockerhub_cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"
                    sh "docker push ${FRONT_IMAGE_NAME}"
                    sh "docker push ${BACK_IMAGE_NAME}"
                }    

            }
        }

        stage("Deploy"){
            steps{
                sh "kubectl apply -f ${K8S_BACKEND}"
                sh "kubectl apply -f ${K8S_FRONTEND}"                
 
            }
        }
    }
}