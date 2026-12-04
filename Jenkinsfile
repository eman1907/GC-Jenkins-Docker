pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker compose -f docker-compose.build.yml up --exit-code-from build'
            }
            post {
                always {
                    sh 'docker compose -f docker-compose.build.yml down'
                }
            }
        }

        stage('Testes') {
            steps {
                sh 'docker compose -f docker-compose.test.yml up --exit-code-from test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                    sh 'docker compose -f docker-compose.test.yml down'
                }
            }
        }
    }
}
