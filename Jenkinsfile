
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
