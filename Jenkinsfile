
pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = 'booknest'
        BOOKNEST_PORT = '8000'
    }

    triggers {
        githubPush()
        pollSCM('H/2 * * * *')
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling latest code from GitHub...'
                checkout scm
                sh 'git log -1 --pretty=format:"Commit: %h - %s (%an)"'
            }
        }

        stage('Environment Check') {
            steps {
                echo 'Checking Docker environment...'
                sh 'docker --version'
                sh 'docker compose version'
            }
        }

        stage('Unit Tests') {
            steps {
                echo 'Running Jest tests inside Docker...'
                sh 'docker build --target test -t booknest-app-test:${BUILD_NUMBER} ./app'
            }
        }

        stage('Build Images') {
            steps {
                echo 'Building Docker images...'
                sh 'docker compose build'
                sh 'docker images | grep booknest'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying BookNest containers on port 8000...'
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }

        stage('Health Check') {
            steps {
                echo 'Checking BookNest through Nginx...'
                sh '''
                    for i in $(seq 1 30); do
                        if docker compose exec -T nginx wget -qO- http://127.0.0.1/api/health > /tmp/booknest-health.json 2>/dev/null; then
                            if grep -q '"status":"UP"' /tmp/booknest-health.json; then
                                echo "Health check PASSED"
                                cat /tmp/booknest-health.json
                                exit 0
                            fi
                        fi
                        echo "Waiting for application... ($i/30)"
                        sleep 4
                    done

                    echo "Health check FAILED"
                    docker compose ps
                    docker compose logs --tail=50 nginx app
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Build #${BUILD_NUMBER} deployed. Open http://localhost:8000"
        }
        failure {
            echo "FAILED: Build #${BUILD_NUMBER}. Check console output."
        }
        always {
            sh 'docker image rm booknest-app-test:${BUILD_NUMBER} || true'
            sh 'docker image prune -f || true'
        }
    }
}
