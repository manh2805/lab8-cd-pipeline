// Lab 8 - CD Pipeline: Checkout -> Docker Build -> Scan -> Push Registry -> Deploy -> Verify
// Dang Duc Manh - DTC235180119
pipeline {
    agent any

    parameters {
        choice(name: 'PUSH_TARGET', choices: ['private-registry', 'dockerhub'],
               description: 'private-registry: Docker Registry riêng (localhost:5000) | dockerhub: Docker Hub (credential docker-hub-credentials_1)')
    }

    environment {
        DOCKER_USER     = 'manh2805'   // tài khoản Docker Hub (credential docker-hub-credentials_1)
        DOCKER_IMAGE    = "${DOCKER_USER}/devops-lab8-app"
        DOCKER_TAG      = "${env.BUILD_NUMBER}"
        CONTAINER_NAME  = 'lab8-cd-production'
        APP_PORT        = '3002'   // 3000 đang dùng cho stack Docker Compose (Bước 2)
        PRIVATE_REG     = 'localhost:5000'   // container lab8-registry (image registry:2)
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'CD STEP 1/6: CHECKOUT'
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                echo 'CD STEP 2/6: BUILD IMAGE'
                sh '''
                    docker build \
                        -t ${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -t ${DOCKER_IMAGE}:latest \
                        .
                    docker images ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Docker Scan') {
            steps {
                echo 'CD STEP 3/6: SCAN IMAGE'
                sh '''
                    docker scout quickview ${DOCKER_IMAGE}:${DOCKER_TAG} || echo "Scout not available — skip"
                '''
            }
        }

        stage('Push to Registry') {
            steps {
                script {
                    if (params.PUSH_TARGET == 'dockerhub') {
                        env.DEPLOY_IMAGE = "${DOCKER_IMAGE}"
                        echo 'CD STEP 4/6: PUSH TO DOCKER HUB'
                        withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials_1', usernameVariable: 'HUB_USER', passwordVariable: 'HUB_PASS')]) {
                            sh '''
                                echo "$HUB_PASS" | docker login -u "$HUB_USER" --password-stdin
                                docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                                docker push ${DOCKER_IMAGE}:latest
                                docker logout
                            '''
                        }
                    } else {
                        env.DEPLOY_IMAGE = "${PRIVATE_REG}/devops-lab8-app"
                        echo 'CD STEP 4/6: PUSH TO PRIVATE REGISTRY (localhost:5000)'
                        sh '''
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DEPLOY_IMAGE}:${DOCKER_TAG}
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DEPLOY_IMAGE}:latest
                            docker push ${DEPLOY_IMAGE}:${DOCKER_TAG}
                            docker push ${DEPLOY_IMAGE}:latest
                            echo "=== Registry catalog ==="
                            curl -s http://host.docker.internal:5000/v2/devops-lab8-app/tags/list
                        '''
                    }
                }
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'CD STEP 5/6: DEPLOY CONTAINER'
                sh '''
                    # Stop & remove container cũ nếu có
                    docker stop ${CONTAINER_NAME} 2>/dev/null || true
                    docker rm ${CONTAINER_NAME} 2>/dev/null || true

                    # Xóa image local để container được pull lại từ registry
                    docker rmi ${DEPLOY_IMAGE}:${DOCKER_TAG} 2>/dev/null || true
                    docker pull ${DEPLOY_IMAGE}:${DOCKER_TAG}

                    # Deploy container mới
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p ${APP_PORT}:3000 \
                        -e NODE_ENV=production \
                        --restart unless-stopped \
                        ${DEPLOY_IMAGE}:${DOCKER_TAG}
                    docker ps --filter name=${CONTAINER_NAME}
                '''
            }
        }

        stage('Verify Deploy') {
            steps {
                echo 'CD STEP 6/6: VERIFY'
                sh '''
                    sleep 3
                    curl -f http://host.docker.internal:${APP_PORT}/health || exit 1
                    echo ""
                    curl http://host.docker.internal:${APP_PORT}/
                '''
            }
        }
    }

    post {
        success {
            echo "CD PIPELINE SUCCESS — Deployed ${env.DEPLOY_IMAGE}:${DOCKER_TAG}"
        }
        failure {
            echo "CD PIPELINE FAILED — Check logs!"
        }
        always {
            cleanWs()
        }
    }
}
