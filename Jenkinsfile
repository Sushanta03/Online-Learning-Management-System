#testing new commit 2#
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sushzmah/lms-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                    docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }
            stage('Deploy to App Servers') {
            steps {
                sh '''
                    ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook \
                    -i /var/lib/jenkins/ansible-lms/inventory \
                    /var/lib/jenkins/ansible-lms/deploy_lms.yml
                '''
            }
        }
    }

}
