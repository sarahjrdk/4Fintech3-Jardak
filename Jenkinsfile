pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout GitHub') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sarahjrdk/4Fintech3-Jardak.git'
            }
        }

        stage('Compilation et tests Maven') {
            steps {
                dir('backend') {
                    sh 'mvn -B clean verify'
                }
            }
        }

        stage('SonarQube et Quality Gate') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        withCredentials([string(
                            credentialsId: 'sonarqube-token',
                            variable: 'SONAR_TOKEN'
                        )]) {
                            sh '''
                                mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                                -Dsonar.projectKey=4Fintech3-Jardak-Backend \
                                -Dsonar.projectName=4Fintech3-Jardak-Backend \
                                -Dsonar.qualitygate.wait=true \
                                -Dsonar.qualitygate.timeout=300
                            '''
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'mysql-password',
                        variable: 'MYSQL_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker compose -p devops-appgestiondesprojets build backend frontend
                    '''
                }
            }
        }

        stage('Deploiement Docker Compose') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'mysql-password',
                        variable: 'MYSQL_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker compose -p devops-appgestiondesprojets up -d --no-deps --wait backend frontend
                    '''
                }
            }
        }

        stage('Verification du deploiement') {
            steps {
                sh 'docker ps'
                sh '''
                    curl --retry 10 --retry-delay 3 \
                         --retry-connrefused -fsS \
                         http://localhost:4200/ -o /dev/null
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline CI/CD execute avec succes !'
        }

        failure {
            echo 'Echec du pipeline CI/CD.'
        }
    }
}
