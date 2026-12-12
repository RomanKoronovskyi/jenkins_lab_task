pipeline {
    agent any

    tools {
        nodejs 'node'
    }

    environment {
        CI = 'true'
    }

    stages {
        stage('Init Env') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.IMAGE_NAME = 'nodemain'
                        env.IMAGE_TAG = 'v1.0'
                        env.APP_PORT = '3000'
                        env.CONTAINER_NAME = 'app-main'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodedev'
                        env.IMAGE_TAG = 'v1.0'
                        env.APP_PORT = '3001'
                        env.CONTAINER_NAME = 'app-dev'
                    } else {
                        error("Unsupported branch: ${env.BRANCH_NAME}")
                    }
                }
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Docker build') {
            steps {
                sh "docker build -t ${env.IMAGE_NAME}:${env.IMAGE_TAG} ."
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${env.CONTAINER_NAME} || true
                    docker run -d --name ${env.CONTAINER_NAME} --expose ${env.APP_PORT} -p ${env.APP_PORT}:3000 ${env.IMAGE_NAME}:${env.IMAGE_TAG}
                """
            }
        }
    }
}
