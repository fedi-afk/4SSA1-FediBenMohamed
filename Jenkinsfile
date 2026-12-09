// Pipeline CI/CD - Projet DevOps 4SSA1 (Fedi Ben Mohamed)
// Job Jenkins "Pipeline script from SCM" : Jenkins lit ce fichier dans le dépôt GitHub
// avec le credential SSH "github-credentials".
//
//  CI      : Git -> clean -> compile -> tests (JUnit + JaCoCo) -> SonarQube -> Quality Gate -> JAR
//  Docker  : build des images backend/frontend -> push Docker Hub (si configuré)
//  CD      : docker compose up (MySQL + backend + frontend + Prometheus + Grafana) -> vérification

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)   // la récupération du code est faite dans un stage dédié
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    tools {
        jdk   'JAVA_HOME'   // Manage Jenkins > Tools > JDK   (/usr/lib/jvm/java-21-openjdk-amd64)
        maven 'M2_HOME'     // Manage Jenkins > Tools > Maven (/usr/share/maven)
    }

    environment {
        BACKEND        = 'backend'
        // Règle de nommage des images : nomprenom-classe-nomProjet (Docker exige des minuscules)
        BACKEND_IMAGE  = 'benmohamedfedi-4ssa1-gestionprojets-backend'
        FRONTEND_IMAGE = 'benmohamedfedi-4ssa1-gestionprojets-frontend'
    }

    stages {

        stage('Récupération du code (Git)') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Nettoyage') {
            steps {
                dir("${BACKEND}") { sh 'mvn -B clean' }
            }
        }

        stage('Compilation') {
            steps {
                dir("${BACKEND}") { sh 'mvn -B compile' }
            }
        }

        stage('Tests unitaires') {
            steps {
                // "test" lance JUnit ; JaCoCo calcule la couverture (target/site/jacoco/jacoco.xml)
                dir("${BACKEND}") { sh 'mvn -B test' }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                // "SonarQube" = serveur déclaré dans Manage Jenkins > System > SonarQube servers
                // (URL + credential sonar-token injectés automatiquement, le token n'est jamais dans Git)
                withSonarQubeEnv('SonarQube') {
                    dir("${BACKEND}") { sh 'mvn -B sonar:sonar' }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // SonarQube rappelle Jenkins (webhook) quand l'analyse est terminée
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Génération du JAR') {
            steps {
                dir("${BACKEND}") { sh 'mvn -B package -DskipTests' }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
                }
            }
        }

        stage('Build images Docker') {
            steps {
                sh '''
                    docker compose build backend frontend
                    docker tag ${BACKEND_IMAGE}:latest  ${BACKEND_IMAGE}:${BUILD_NUMBER}
                    docker tag ${FRONTEND_IMAGE}:latest ${FRONTEND_IMAGE}:${BUILD_NUMBER}
                    docker images | grep benmohamedfedi
                '''
            }
        }

        stage('Push Docker Hub') {
            // Activé si la variable globale DOCKERHUB_USER est définie (Manage Jenkins > System > Global properties).
            // Authentification : l'utilisateur jenkins de la VM est connecté à Docker Hub une seule fois avec
            // "sudo -u jenkins -H docker login" (connexion web, aucun mot de passe/token dans Jenkins ni dans Git).
            when { expression { return env.DOCKERHUB_USER?.trim() } }
            steps {
                sh '''
                    if ! grep -q "index.docker.io" "$HOME/.docker/config.json" 2>/dev/null; then
                        echo "Jenkins n'est pas connecté à Docker Hub (sudo -u jenkins -H docker login) : push ignoré"
                        exit 0
                    fi
                    for img in ${BACKEND_IMAGE} ${FRONTEND_IMAGE}; do
                        for tag in ${BUILD_NUMBER} latest; do
                            docker tag $img:$tag $DOCKERHUB_USER/$img:$tag
                            docker push $DOCKERHUB_USER/$img:$tag
                        done
                    done
                '''
            }
        }

        stage('Déploiement (Docker Compose)') {
            steps {
                // MySQL -> backend -> frontend (+ Prometheus, Grafana) sur le réseau devops-net
                sh 'docker compose up -d --remove-orphans'
            }
        }

        stage('Vérification du déploiement') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        curl -sf http://localhost:8089/actuator/health && break
                        sleep 5
                    done
                    echo
                    curl -sf -o /dev/null -w "Frontend HTTP %{http_code}\\n" http://localhost:8081/
                    curl -sf http://localhost:8081/api/projet/all > /dev/null && echo "API via Nginx : OK"
                    docker compose ps
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline terminé avec succès : app sur http://localhost:8081 , Grafana sur http://localhost:3000'
        }
        failure {
            echo 'Le pipeline a échoué : voir le stage en rouge (Blue Ocean) et ses logs.'
        }
    }
}
