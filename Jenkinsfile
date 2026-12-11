pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.9'
    }

    environment {
        DOCKER_IMAGE = "aaadeshmukh98/java-3tier-app"
        IMAGE_TAG    = "${BUILD_NUMBER}"
    }

    stages {
        stage('1. Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Adi-Gits/3-tier_Spring-Boot_Project.git'
            }
        }

        stage('2. Maven Build & Unit Tests') {
            steps {
                sh 'mvn clean package'
            }
        } 

        stage('3. Docker Build') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('4. Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:${IMAGE_TAG}"
                    sh "docker push ${DOCKER_IMAGE}:latest"
                    sh 'docker logout'
                }
            }
        }

       
stage('5. K8s Deploy') {
    steps {
        withEnv([
            'HOME=/var/lib/jenkins',
            'KUBECONFIG=/var/lib/jenkins/.kube/config',
            'AWS_SHARED_CREDENTIALS_FILE=/var/lib/jenkins/.aws/credentials'
        ]) {
            sh "sed -i 's|${DOCKER_IMAGE}:.*|${DOCKER_IMAGE}:${IMAGE_TAG}|g' Manifest.yml"
            sh 'kubectl apply -f Manifest.yml'
        }
     }
   } 
}

    post {
        always {
            sh "docker rmi ${DOCKER_IMAGE}:${IMAGE_TAG} || true"
        }
    }
}
