pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID        = '491960540448'
        AWS_DEFAULT_REGION    = 'ap-southeast-2'
        ECR_REPO_NAME         = 'shahista-flask-app'
        ECR_URI               = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com/${ECR_REPO_NAME}"
        IMAGE_TAG             = "${BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2.Unit Test Gate') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -q -r requirements.txt pytest
                    PYTHONPATH=. pytest -v
                '''
            }
        }

        stage('3. Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${ECR_REPO_NAME}:${IMAGE_TAG} ${ECR_URI}:${IMAGE_TAG}"
                sh "docker tag ${ECR_REPO_NAME}:${IMAGE_TAG} ${ECR_URI}:latest"
            }
        }

        stage('4. Push to AWS ECR') {
            steps {
                withCredentials([
                    string(credentialsId: 'aws-access-key-id', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'AWS_Secret_access_key', variable: 'AWS_SECRET_ACCESS_KEY')         
                ]) {
                    sh '''
                        set -e
                        PASS=$(aws ecr get-login-password --region ${AWS_DEFAULT_REGION})
                        echo "$PASS" | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com

                        docker push ${ECR_URI}:${IMAGE_TAG}
                        docker push ${ECR_URI}:latest
                    '''
                }
            }
        }

        stage('5. Deploy to AWS EC2') {
            steps {
                withCredentials([
                    string(credentialsId: 'ec2-public-ip', variable: 'EC2_HOST')
                ]) {
                    sshagent(credentials: ['ec2-ssh-key']) {
                        sh '''
                            ssh -o StrictHostKeyChecking=no ubuntu@${EC2_HOST} "
                                aws ecr get-login-password --region ${AWS_DEFAULT_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com

                                docker pull ${ECR_URI}:latest

                                docker stop shahista-flask-app || true
                                docker rm shahista-flask-app || true

                                docker run -d \
                                  --name shahista-flask-app \
                                  --restart unless-stopped\
                                  -p 80:5000 \
                                  ${ECR_URI}:latest
                            "
                        '''
                    }
                }
            }
        }

        stage('6. Health Check') {
            steps {
                withCredentials([
                    string(credentialsId: 'ec2-public-ip', variable: 'EC2_HOST')
                ]) {
                    sh '''
                        sleep 20
                        curl -f http://${EC2_HOST}/health
                    '''
                }
            }
        }
    }

    post {
        success {
            mail(
                to: 'shahistasultana1999@gmail.com',
                subject: "SUCCESS: Build #${BUILD_NUMBER}",
                body: "Pipeline completed successfully."
            )
        }

        failure {
            mail(
                to: 'shahistasultana1999@gmail.com',
                subject: "FAILURE: Build #${BUILD_NUMBER}",
                body: "Pipeline failed. Check Jenkins console logs."
            )
        }

        always {
            sh 'rm -rf .venv || true'
        }
    }
}
