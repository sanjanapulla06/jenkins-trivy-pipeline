pipeline {
    agent any

    environment {
        IMAGE_NAME = "sample-app"
        IMAGE_TAG = "latest"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ./sample-app'
            }
        }

        stage('Install Trivy') {
            steps {
                sh '''
                    if ! command -v trivy &> /dev/null
                    then
                        curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
                    fi
                '''
            }
        }

        stage('Scan Image with Trivy') {
            steps {
                sh '''
                    trivy image \
                      --severity CRITICAL,HIGH \
                      --exit-code 0 \
                      --format table \
                      -o trivy-report.txt \
                      ${IMAGE_NAME}:${IMAGE_TAG}
                '''
                sh 'cat trivy-report.txt'
            }
        }

        stage('Security Gate') {
            steps {
                sh '''
                    trivy image \
                      --severity CRITICAL \
                      --exit-code 1 \
                      ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'trivy-report.txt', allowEmptyArchive: true
        }
        failure {
            echo 'Build failed the security gate: CRITICAL vulnerabilities found.'
        }
        success {
            echo 'Build passed security scan. No CRITICAL vulnerabilities found.'
        }
    }
}
