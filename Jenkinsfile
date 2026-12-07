pipeline {
    agent any
    options {
        timeout(time: 20, unit: 'MINUTES')
    }
    environment {
        IMAGE = 'amineaichi/aichimohamedamine_4fin4_gestionprojets'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Tests') {
            steps {
                sh 'docker rm -f mysql-test || true'
                sh 'docker run -d --name mysql-test -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -p 3306:3306 mysql:8.0'
                sh 'until docker exec mysql-test mysqladmin ping -h localhost -proot --silent; do sleep 3; done'
                sh 'sleep 15'
                dir('backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    sh 'docker rm -f mysql-test || true'
                }
            }
        }
        stage('SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=4Fin4_amine -Dsonar.projectName=4Fin4_amine -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN'
                    }
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest backend'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                    sh 'docker push $IMAGE:latest'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose -p gestionprojets up -d --build'
                sh '''
for i in $(seq 1 24); do
  if curl -sf http://localhost:8082/entreprise/all; then echo; exit 0; fi
  sleep 5
done
exit 1
'''
            }
        }
    }
}
