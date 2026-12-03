
pipeline {
    agent any

    environment {
        APP_DIR = '/opt/SiteDegsToliara'
        SERVER = 'univtol@192.168.10.200'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    test -f index.html
                    test -f style.css
                    test -f compose.yaml
                    test -f nginx/default.conf
                    echo "Verification des fichiers reussie"
                '''
            }
        }

        stage('Transfert vers Ubuntu') {
            steps {
                sshagent(credentials: ['ubuntu-ssh']) {
                    sh '''
                        rsync -rlz --delete \
                          --exclude='.git' \
                          ./ ${SERVER}:${APP_DIR}/
                    '''
                }
            }
        }

        stage('Deploiement Docker') {
            steps {
                sshagent(credentials: ['ubuntu-ssh']) {
                    sh '''
                        ssh ${SERVER} "
                            cd ${APP_DIR} &&
                            docker compose config -q &&
                            docker compose up -d --force-recreate &&
                            docker compose ps
                        "
                    '''
                }
            }
        }

        stage('Verification du site') {
            steps {
                sshagent(credentials: ['ubuntu-ssh']) {
                    sh '''
                        ssh ${SERVER} \
                          "curl -fsS http://127.0.0.1:8081/ > /dev/null"

                        ssh ${SERVER} \
                          "curl -kfsS https://127.0.0.1:8443/ > /dev/null"

                        echo "SiteDegsToliara deploye avec succes"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'DEPLOIEMENT REUSSI'
        }
        failure {
            echo 'ECHEC DU DEPLOIEMENT'
        }
    }
}
