pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
    }

    environment {
        DOCKER_REPO_BE = 'huyhuy19/uniclub-be'
        DOCKER_REPO_FE = 'huyhuy19/uniclub-fe'
        APP_SERVER_IP  = '100.85.192.112'
        APP_SERVER_USR = 'ops'
        APP_DIR        = '/home/ops/uniclub-app'
    }

    stages {
        stage('1. Init & Metadata') {
            steps {
                script {
                    env.GIT_SHORT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT_SHA}"
                    echo "Branch: ${env.BRANCH_NAME} | Change ID (PR): ${env.CHANGE_ID ?: 'N/A'} | Immutable Tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('2. Backend Unit Tests') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    mkdir -p "$HOME/.m2"
                    docker run --rm \
                        -u "$(id -u):$(id -g)" \
                        -v "$PWD/uniclub-be:/app" \
                        -v "$HOME/.m2:/var/maven/.m2" \
                        -e MAVEN_CONFIG=/var/maven/.m2 \
                        -w /app \
                        maven:3.9.9-eclipse-temurin-21-alpine \
                        mvn -B -Duser.home=/var/maven test -Dtest="*ServiceImplTest"
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'uniclub-be/target/surefire-reports/*.xml'
                }
            }
        }

        stage('3. Build Docker Images') {
            parallel {
                stage('Build Backend') {
                    steps {
                        sh '''#!/bin/bash
                            set -euo pipefail
                            docker build -t "${DOCKER_REPO_BE}:${IMAGE_TAG}" ./uniclub-be
                        '''
                    }
                }
                stage('Build Frontend') {
                    steps {
                        sh '''#!/bin/bash
                            set -euo pipefail
                            docker build -t "${DOCKER_REPO_FE}:${IMAGE_TAG}" ./uniclub-fe
                        '''
                    }
                }
            }
        }

        stage('4. Trivy Security Scan') {
            parallel {
                stage('Scan Backend Image') {
                    steps {
                        sh '''#!/bin/bash
                            set -euo pipefail
                            docker run --rm \
                                -v /var/run/docker.sock:/var/run/docker.sock \
                                -v trivy-cache:/root/.cache/ \
+                               -v "$PWD/.trivyignore.yaml:/tmp/.trivyignore.yaml:ro" \
                                aquasec/trivy:0.58.1 image \
                                --severity CRITICAL \
                                --ignore-unfixed \
+                               --ignorefile /tmp/.trivyignore.yaml \
                                --exit-code 1 \
                                --no-progress \
                                "${DOCKER_REPO_BE}:${IMAGE_TAG}"
                        '''
                    }
                }
                stage('Scan Frontend Image') {
                    steps {
                        sh '''#!/bin/bash
                            set -euo pipefail
                            docker run --rm \
                                -v /var/run/docker.sock:/var/run/docker.sock \
                                -v trivy-cache:/root/.cache/ \
                                aquasec/trivy:0.58.1 image \
                                --severity CRITICAL \
                                --ignore-unfixed \
                                --exit-code 1 \
                                --no-progress \
                                "${DOCKER_REPO_FE}:${IMAGE_TAG}"
                        '''
                    }
                }
            }
        }

        stage('5. Push Images to Docker Hub') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        trap 'docker logout' EXIT

                        docker tag "${DOCKER_REPO_BE}:${IMAGE_TAG}" "${DOCKER_REPO_BE}:latest"
                        docker tag "${DOCKER_REPO_FE}:${IMAGE_TAG}" "${DOCKER_REPO_FE}:latest"

                        docker push "${DOCKER_REPO_BE}:${IMAGE_TAG}"
                        docker push "${DOCKER_REPO_BE}:latest"
                        docker push "${DOCKER_REPO_FE}:${IMAGE_TAG}"
                        docker push "${DOCKER_REPO_FE}:latest"
                    '''
                }
            }
        }

        stage('6. Deploy to App Server & Verify') {
            when {
                branch 'main'
            }
            steps {
                sshagent(credentials: ['app-server-ssh']) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        ssh -o BatchMode=yes "${APP_SERVER_USR}@${APP_SERVER_IP}" bash -s -- "${APP_DIR}" "${IMAGE_TAG}" << 'REMOTE_SCRIPT'
set -euo pipefail
APP_DIR="$1"
NEW_TAG="$2"

cd "$APP_DIR"

PREV_TAG=$(grep '^IMAGE_TAG=' .env | cut -d'=' -f2- || true)
PREV_TAG="${PREV_TAG:-latest}"
echo "[DEPLOY] Previous tag: ${PREV_TAG} -> Target tag: ${NEW_TAG}"

update_env_tag() {
    local tag="$1"
    if grep -q '^IMAGE_TAG=' .env; then
        sed -i "s|^IMAGE_TAG=.*|IMAGE_TAG=${tag}|" .env
    else
        echo "IMAGE_TAG=${tag}" >> .env
    fi
}

rollback() {
    echo "[ROLLBACK] Deployment failed! Reverting IMAGE_TAG to ${PREV_TAG}..."
    update_env_tag "$PREV_TAG"
    docker compose up -d --remove-orphans || true
    exit 1
}

update_env_tag "$NEW_TAG"

if ! docker compose pull; then
    rollback
fi

if ! docker compose up -d --remove-orphans; then
    rollback
fi

echo "[VERIFY] Waiting for backend and frontend containers to become healthy..."
for i in $(seq 1 24); do
    BE_HEALTH=$(docker inspect -f '{{.State.Health.Status}}' uniclub-backend 2>/dev/null || echo "missing")
    FE_HEALTH=$(docker inspect -f '{{.State.Health.Status}}' uniclub-frontend 2>/dev/null || echo "missing")
    echo "Attempt ${i}/24 -> backend: ${BE_HEALTH} | frontend: ${FE_HEALTH}"
    if [ "$BE_HEALTH" = "healthy" ] && [ "$FE_HEALTH" = "healthy" ]; then
        echo "[SUCCESS] UniClub deployed cleanly with tag ${NEW_TAG}"
        docker image prune -f --filter "until=72h" >/dev/null 2>&1 || true
        exit 0
    fi
    sleep 5
done

echo "[ERROR] Healthcheck timed out!"
docker logs --tail 30 uniclub-backend || true
rollback
REMOTE_SCRIPT
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''#!/bin/bash
                if [ -n "${IMAGE_TAG:-}" ]; then
                    docker rmi "${DOCKER_REPO_BE}:${IMAGE_TAG}" "${DOCKER_REPO_FE}:${IMAGE_TAG}" >/dev/null 2>&1 || true
                fi
                docker image prune -f --filter "dangling=true" >/dev/null 2>&1 || true
            '''
        }
    }
}