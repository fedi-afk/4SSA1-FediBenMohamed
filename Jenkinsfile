// Pipeline CI - Projet DevOps 4SSA1 (Fedi Ben Mohamed)
// Job Jenkins de type "Pipeline script from SCM" : Jenkins lit ce fichier depuis le dépôt Git
// en utilisant les credentials GitHub configurés dans le job (ID : github-credentials).

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)   // la récupération du code est faite dans un stage dédié
        timestamps()
    }

    tools {
        jdk   'JAVA_HOME'   // Manage Jenkins > Tools > JDK   (/usr/lib/jvm/java-21-openjdk-amd64)
        maven 'M2_HOME'     // Manage Jenkins > Tools > Maven (/usr/share/maven)
    }

    environment {
        BACKEND = 'backend'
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
                dir("${BACKEND}") {
                    sh 'mvn -B clean'
                }
            }
        }

        stage('Compilation') {
            steps {
                dir("${BACKEND}") {
                    sh 'mvn -B compile'
                }
            }
        }

        stage('Tests unitaires') {
            steps {
                dir("${BACKEND}") {
                    sh 'mvn -B test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: "${BACKEND}/target/surefire-reports/*.xml"
                }
            }
        }

        stage('Génération du JAR') {
            steps {
                dir("${BACKEND}") {
                    sh 'mvn -B package -DskipTests'
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: "${BACKEND}/target/*.jar", fingerprint: true
            echo 'Pipeline CI terminé avec succès : JAR généré et archivé.'
        }
        failure {
            echo 'Le pipeline a échoué : voir le stage en rouge dans Blue Ocean.'
        }
    }
}
