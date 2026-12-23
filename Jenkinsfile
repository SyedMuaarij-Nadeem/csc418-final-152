
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME     = 'shopcalc-152'
        CONTAINER_NAME = 'shopcalc-152'
        HOST_PORT      = '8152'
        CONTAINER_PORT = '8080'
        REG_NO         = 'SP23-BSE-152'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve deployment of ShopCalc-152?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      -p ${HOST_PORT}:${CONTAINER_PORT} \
                      -e REG_NO=${REG_NO} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    set -eu

                    echo "Testing score endpoint: x=5"

                    RESPONSE=$(curl -fsS \
                      --retry 10 \
                      --retry-delay 2 \
                      --retry-all-errors \
                      "http://localhost:${HOST_PORT}/score?x=5")

                    if [ "$RESPONSE" != "59" ]; then
                        echo "FAILED: Expected 59, received $RESPONSE"
                        exit 1
                    fi

                    echo "PASS: score(5) = $RESPONSE"

                    echo "Testing score endpoint: x=0"

                    RESPONSE=$(curl -fsS \
                      --retry 10 \
                      --retry-delay 2 \
                      --retry-all-errors \
                      "http://localhost:${HOST_PORT}/score?x=0")

                    if [ "$RESPONSE" != "9" ]; then
                        echo "FAILED: Expected 9, received $RESPONSE"
                        exit 1
                    fi

                    echo "PASS: score(0) = $RESPONSE"

                    echo "All smoke tests passed!"
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'

            archiveArtifacts artifacts: 'target/shopcalc.jar',
                             allowEmptyArchive: true
        }

        success {
            echo 'SUCCESS: ShopCalc-152 pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: ShopCalc-152 pipeline failed!'
        }

        cleanup {
            sh '''
                docker image prune -f
            '''
        }
    }
}
