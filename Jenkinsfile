pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID        = '491960540448'
        AWS_DEFAULT_REGION    = 'ap-southeast-2'
        ECR_REPO_NAME         = 'shahista-flask-app'
        IMAGE_TAG             = "${BUILD_NUMBER}"
        ECR_URI               = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com/${ECR_REPO_NAME}"
        AWS_ACCESS_KEY_ID     = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('AWS_Secret_access_key')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Test Gate') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt pytest
                    PYTHONPATH=. pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${ECR_REPO_NAME}:${IMAGE_TAG} ${ECR_URI}:${IMAGE_TAG}"
                sh "docker tag ${ECR_REPO_NAME}:${IMAGE_TAG} ${ECR_URI}:latest"
            }
        }

        stage('Push to AWS ECR') {
            steps {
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

    post {
        always {
            sh 'rm -rf .venv'
        }
        success {
            echo "CI Pipeline succeeded! Image pushed: ${ECR_URI}:${IMAGE_TAG}"
        }
        failure {
            echo "CI Pipeline failed! Check stage logs for errors."
        }
    }
}
