pipeline {

    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials-id')
        GITHUB_TOKEN = credentials('gh-token')
        DOCKERHUB_REPO = 'vishwakarma-Kopal/nginx-static-site'
        GITHUB_REPO = 'nginx-static-site'
        TAG = 'latest'
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: "https://github.com/vishwakarma-Kopal/${GITHUB_REPO}.git",
                    branch: 'main',
                    credentialsId: 'gh-token'
                )
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                pwd
                ls -las
                docker build -t ${DOCKERHUB_REPO}:${TAG} .
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials-id', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
                    sh "echo ${DOCKERHUB_PASS} | docker login -u ${DOCKERHUB_USER} --password-stdin"
                    sh "docker push ${DOCKERHUB_REPO}:${TAG}"
                }
            }
        }

    }
}