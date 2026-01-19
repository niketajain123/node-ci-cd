
pipeline {
    agent any
    environment {
        DOCKER_IMAGE = "greet-node"
        DOCKER_TAG = "${BUILD_NUMBER}"
        ECR = "public.ecr.aws/i0q1a8v9" 
        AWS_DEFAULT_REGION = 'us-east-1'
        OUTPUT_FORMAT = "json"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Install') {
            steps {
                sh 'node -v'
                sh 'npm ci'
                sh 'npm test'
            }
        }
        stage('Approval') {
            steps {
                echo "Waiting for approval..."
                input message: "Wanna approve?", ok: "Merge"
            }
        }
        stage('AWS Auth and Docker image build and push') {
           parallel {
        stage('AWS ECR Login') {
            steps {
                withCredentials([
                    string(credentialsId: 'ACCESS_KEY_ID', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'AWS_SECRET_ACCESS_KEY', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                    sh '''
                        set -e
                        aws ecr-public get-login-password --region "$AWS_DEFAULT_REGION" \
                          | docker login --username AWS --password-stdin "$ECR"
                    '''
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh '''
                    set -e
                    docker build -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }
    }
}

stage('Tag & Push') {
    steps {
        // Re-login to be safe in case token expired or parallel branch ran earlier
        withCredentials([
            string(credentialsId: 'ACCESS_KEY_ID', variable: 'AWS_ACCESS_KEY_ID'),
            string(credentialsId: 'AWS_SECRET_ACCESS_KEY', variable: 'AWS_SECRET_ACCESS_KEY')
        ]) {
            sh '''
                set -e
                aws ecr-public get-login-password --region "$AWS_DEFAULT_REGION" \
                  | docker login --username AWS --password-stdin "$ECR"

                docker tag "$DOCKER_IMAGE:latest" "$ECR/$DOCKER_IMAGE:$DOCKER_TAG"
                docker push "$ECR/$DOCKER_IMAGE:$DOCKER_TAG"
            '''
        }
    }
        }
    }
    post {
        success {
            script {
                if (env.BRANCH_NAME == 'main') {
                    build job: 'Greet-Node/Continuous Deployment (K8S)', parameters: [
                        string(name: 'IMAGE_TAG', value: DOCKER_TAG),
                        string(name: 'IMAGE_REPO', value: "${ECR}/${DOCKER_IMAGE}")
                    ], wait: false
                
                }
                echo "parameter passed"
            }
        }
    }
}
