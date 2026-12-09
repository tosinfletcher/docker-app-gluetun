@Library('tosinlab-jenkinslib') _

pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    parameters {
        string(name: 'BRANCH_NAME', defaultValue: 'main', description: 'Branch to deploy')
    }

    environment {
        APP_NAME = 'docker-app-gluetun'
    }

    stages {
        stage('Checkout') {
            steps {
                checkoutRepo(repo: env.APP_NAME)
            }
        }
        stage('Deploy') {
            steps {
                composeDeploy(
                    project: env.APP_NAME,
                    composeFile: 'docker-compose.yaml',
                    envFile: 'gluetun-env-file')
            }
        }
        stage('Verify VPN Health') {
            steps {
                echo '[+] Waiting for Gluetun to establish VPN tunnel...'
                sh '''
                    timeout 60s bash -c '
                    until docker exec gluetun wget -qO- ifconfig.me/ip; do
                        echo "Waiting for VPN tunnel..."
                        sleep 5
                    done'
                '''
                echo '[+] VPN Tunnel verified.'
            }
        }
        stage('Trigger Downstream Deploys') {
            steps {
                echo '[+] Triggering media stack job...'
                build job: 'build-docker-app-media-stack', wait: true, propagate: true
            }
        }
        stage('Post-Deploy Check') {
            steps {
                script {
                    echo '[+] Verifying project docker-app-gluetun...'
                    def status = sh(script: "docker inspect -f '{{.State.Status}}' gluetun", returnStdout: true).trim()
                    echo "Gluetun status: ${status}"
                    if (status != 'running') {
                        error "Gluetun is not running (Status: ${status}). Aborting downstream triggers."
                    }
                    sh "docker exec gluetun wget -qO- ifconfig.me/ip || echo 'Could not fetch IP'"
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished. Cleaning up workspace...'
            pipelineDefaults()
        }
        success {
            pipelineDefaults(phase: 'success',
                text: 'Gluetun is UP and Healthy. Triggering SearXNG and qBittorrent...')
        }
        failure {
            echo 'Deployment failed. Check Gluetun logs for VPN handshake issues.'
            pipelineDefaults(phase: 'failure', label: 'Gluetun')
        }
    }
}
