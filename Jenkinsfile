// Exécute la commande adaptée au système (Linux : sh, Windows : bat)
def runCmd(String unixCmd, String winCmd) {
    if (isUnix()) { sh unixCmd } else { bat winCmd }
}

pipeline {
    agent any

    // Partie 5 : build automatique à chaque push GitHub
    triggers {
        githubPush()
    }

    environment {
        BACKEND_IMAGE  = "emp_backend"
        FRONTEND_IMAGE = "emp_frontend"
        DOCKERHUB_CREDENTIALS = "dockerhub-cred"
        BACKEND  = "emp_backend"
        FRONTEND = "emp_frontend"
        GIT_REPO = "https://github.com/gobjioussama969/employee-management.git"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "==> Récupération du code source depuis GitHub"
                git branch: 'main', credentialsId: 'github-cred', url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir("${BACKEND}") {
                    runCmd('chmod +x mvnw && ./mvnw -B -Dtest=EmployeeControllerUnitTest test',
                           'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test')
                }
            }
        }

        stage('Tests d’intégration - Spring Boot + H2') {
            steps {
                dir("${BACKEND}") {
                    runCmd('./mvnw -B -Dtest=EmployeeControllerIntegrationTest test',
                           'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test')
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir("${BACKEND}") {
                    runCmd('./mvnw -B -DskipTests package',
                           'mvnw.cmd -B -DskipTests package')
                }
            }
        }

        // Un seul stage de build, backend et frontend en parallèle
        stage('Build Docker Images') {
            parallel {
                stage('Build emp -- backend') {
                    steps {
                        runCmd('docker build -t $BACKEND_IMAGE:latest $BACKEND',
                               'docker build -t %BACKEND_IMAGE%:latest %BACKEND%')
                    }
                }
                stage('Build emp -- frontend') {
                    steps {
                        runCmd('docker build -t $FRONTEND_IMAGE:latest $FRONTEND',
                               'docker build -t %FRONTEND_IMAGE%:latest %FRONTEND%')
                    }
                }
            }
        }

        stage('Push Docker Image emp -- backend') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
                    runCmd('''
                        echo "$DOCKERHUB_PASS" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker tag $BACKEND_IMAGE:latest $DOCKERHUB_USER/$BACKEND_IMAGE:latest
                        docker push $DOCKERHUB_USER/$BACKEND_IMAGE:latest
                        docker logout
                    ''', '''
                        echo %DOCKERHUB_PASS%| docker login -u %DOCKERHUB_USER% --password-stdin || exit /b 1
                        docker tag %BACKEND_IMAGE%:latest %DOCKERHUB_USER%/%BACKEND_IMAGE%:latest || exit /b 1
                        docker push %DOCKERHUB_USER%/%BACKEND_IMAGE%:latest || exit /b 1
                        docker logout
                    ''')
                }
            }
        }

        stage('Push Docker Image emp -- frontend') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
                    runCmd('''
                        echo "$DOCKERHUB_PASS" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker tag $FRONTEND_IMAGE:latest $DOCKERHUB_USER/$FRONTEND_IMAGE:latest
                        docker push $DOCKERHUB_USER/$FRONTEND_IMAGE:latest
                        docker logout
                    ''', '''
                        echo %DOCKERHUB_PASS%| docker login -u %DOCKERHUB_USER% --password-stdin || exit /b 1
                        docker tag %FRONTEND_IMAGE%:latest %DOCKERHUB_USER%/%FRONTEND_IMAGE%:latest || exit /b 1
                        docker push %DOCKERHUB_USER%/%FRONTEND_IMAGE%:latest || exit /b 1
                        docker logout
                    ''')
                }
            }
        }

        stage('Déploiement avec Docker Compose') {
            steps {
                runCmd('docker compose up -d', 'docker compose up -d')
            }
        }
    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml', allowEmptyResults: true
        }
        success { echo 'Pipeline terminé : tests validés, images construites, publiées et déployées.' }
        failure { echo 'Pipeline en échec : consulter le stage et les rapports de tests.' }
    }
}