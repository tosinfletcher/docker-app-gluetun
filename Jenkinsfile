pipeline {
    agent any

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to deploy')
    }

    environment {
        JENKINS_JOB_WEBHOOK_URL = credentials('jenkins-job-webhook-url')
        // Set COMPOSE_PROJECT_NAME to avoid conflicts in other compose projects run nearby
        COMPOSE_PROJECT_NAME = 'docker-app-gluetun'
        // Define the compose file path relative to the workspace root
        COMPOSE_FILE = 'docker-compose.yaml'
    }

    options {
        // Prevent the first automatic checkout
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir() // clean start to avoid partial git dirs
                checkout scm
            }
        }

        stage('Deploy Gluetun') {
            steps {
                echo "Deploying Gluetun using ${env.COMPOSE_FILE}..."
                withCredentials([
                    file(credentialsId: 'gluetun-env-file', variable: 'ENV_FILE')
                ]) {
                    sh """
                        echo "[+] Injecting .env from Jenkins secret"
                        cp "${ENV_FILE}" .env

                        echo "Pulling latest images..."
                        docker compose -f ${env.COMPOSE_FILE} pull

                        echo "Starting QBittorrent Service..."
                        # Use -d for detached mode
                        docker compose -f ${env.COMPOSE_FILE} up -d --remove-orphans --force-recreate
                    """
                }
            }
        }

        stage('Verify VPN Health') {
            steps {
                echo "[+] Waiting for Gluetun to establish VPN tunnel..."
                // Logic: Wait up to 60s for the public IP to be detectable inside the container
                sh """
                    timeout 60s bash -c '
                    until docker exec gluetun wget -qO- ifconfig.me/ip; do
                        echo "Waiting for VPN tunnel..."
                        sleep 5
                    done'
                """
                echo "[+] VPN Tunnel verified."
            }
        }

        stage('Trigger Downstream Deploys') {
            parallel {
                stage('Trigger qBittorrent') {
                    steps {
                        echo "[+] Triggering qBittorrent job..."
                        build job: 'build-docker-app-qbittorrent', wait: true, propagate: true
                    }
                }
                stage('Trigger SearXNG') {
                    steps {
                        echo "[+] Triggering SearXNG job..."
                        build job: 'build-docker-app-searxng', wait: true, propagate: true
                    }
                }
            }
        }

        stage('Post-Deploy Check') {
            steps {
                script {
                    echo "[+] Verifying project ${env.COMPOSE_PROJECT_NAME}..."
                    // Get the status of the gluetun container specifically
                    def status = sh(script: "docker inspect -f '{{.State.Status}}' gluetun", returnStdout: true).trim()
                    echo "Gluetun status: ${status}"
                    
                    if (status != 'running') {
                        error "Gluetun is not running (Status: ${status}). Aborting downstream triggers."
                    }

                    // Log the assigned VPN IP for Jenkins console traceability
                    sh "docker exec gluetun wget -qO- ifconfig.me/ip || echo 'Could not fetch IP'"
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished. Cleaning up workspace...'
            // Clean workspace to remove sensitive .env files pulled from credentials
            cleanWs()
        }
        success {
            echo 'Gluetun Deployment successful! Downstream triggers initiated.'
            // Optional: Send a success notification if you want to track stable deploys
            sh """
                curl -X POST -H 'Content-type: application/json' \
                --data '{"text": "✅ Gluetun is UP and Healthy. Triggering SearXNG and qBittorrent..."}' \
                ${JENKINS_JOB_WEBHOOK_URL}
            """
        }
        failure {
            echo 'Deployment failed. Check Gluetun logs for VPN handshake issues.'
            sh """
                curl -X POST -H 'Content-type: application/json' \
                --data '{
                    "text": "🚨 *Gluetun Deploy Failed!* \nJob: `${env.JOB_NAME}` \nBuild: `${env.BUILD_NUMBER}` \nCheck logs: ${env.BUILD_URL}"
                }' \
                ${JENKINS_JOB_WEBHOOK_URL}
            """
        }
    }
}