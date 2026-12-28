
pipeline {
    agent {
        label 'agent_bensz'
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        timestamps()
    }

    parameters {
        choice(
            name: 'SRODOWISKO',
            choices: ['TEST', 'PROD'],
            description: 'Środowisko wdrożenia'
        )
        string(
            name: 'WERSJA',
            defaultValue: '',
            description: 'Numer wcześniejszego buildu z artefaktem (wymagany dla PROD)'
        )
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {

        stage('Checkout') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                checkout scm
            }
        }

        stage('Walidacja') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh 'ansible-playbook wdrozenie_portalu.yml --syntax-check'
                sh 'ansible-lint wdrozenie_portalu.yml'
            }
        }

        stage('Przygotowanie wersji') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                script {
                    env.KOMMIT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.DATA_WERSJI = sh(
                        script: 'date -Iseconds',
                        returnStdout: true
                    ).trim()
                }

                writeFile(
                    file: 'strona/version.json',
                    text: """{
  "build": "${env.BUILD_NUMBER}",
  "commit": "${env.KOMMIT}",
  "data": "${env.DATA_WERSJI}"
}
"""
                )

                sh '''
                    tar -czf portal-package.tar.gz \
                        strona \
                        wdrozenie_portalu.yml \
                        zadania \
                        inventory.yml \
                        ansible.cfg \
                        requirements.yml
                '''
            }
        }

        stage('Wdrożenie TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                ansiblePlaybook(
                    installation: 'ansible',
                    playbook: 'wdrozenie_portalu.yml',
                    inventory: 'inventory.yml',
                    limit: 'test',
                    credentialsId: 'jenkins_deploy_key',
                    colorized: true
                )
            }
        }

        stage('Testy TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh '''
                    set -e
                    OK=0

                    for i in 1 2 3 4 5; do
                        if curl --resolve www-test.bensz.lan:80:192.168.60.12 \
                            -fsS http://www-test.bensz.lan/ \
                            -o /tmp/portal-home.html; then

                            grep -q "Dawid Bensz" /tmp/portal-home.html

                            test "$(curl --resolve www-test.bensz.lan:80:192.168.60.12 \
                                -fsS http://www-test.bensz.lan/health)" = "OK"

                            curl --resolve www-test.bensz.lan:80:192.168.60.12 \
                                -fsS http://www-test.bensz.lan/version.json \
                                -o /tmp/portal-version.json

                            python3 -c "import json; d=json.load(open('/tmp/portal-version.json')); assert d['build']=='${BUILD_NUMBER}'"

                            curl --resolve www-test.bensz.lan:80:192.168.60.12 \
                                -fsS http://www-test.bensz.lan/srodowisko.json \
                                | grep -q TEST

                            OK=1
                            break
                        fi

                        echo "Próba $i nieudana. Ponawiam..."
                        sleep 5
                    done

                    test "$OK" = "1"
                '''
            }
        }

        stage('Archiwizacja artefaktu TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                archiveArtifacts(
                    artifacts: 'portal-package.tar.gz',
                    fingerprint: true
                )
            }
        }

        stage('Pobranie artefaktu PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    if (!(params.WERSJA ==~ /^[0-9]+$/)) {
                        error('Dla PROD podaj poprawny numer buildu w polu WERSJA.')
                    }
                }

                copyArtifacts(
                    projectName: env.JOB_NAME,
                    selector: specific(params.WERSJA),
                    filter: 'portal-package.tar.gz',
                    target: 'release'
                )

                sh '''
                    test -s release/portal-package.tar.gz
                    tar -xzf release/portal-package.tar.gz -C release
                '''
            }
        }

        stage('Zatwierdzenie PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    env.KOMMIT_PROD = sh(
                        script: "python3 -c \"import json; print(json.load(open('release/strona/version.json'))['commit'])\"",
                        returnStdout: true
                    ).trim()
                }

                input(
                    message: "Zatwierdź wdrożenie buildu ${params.WERSJA}, commit ${env.KOMMIT_PROD} na PROD.",
                    ok: 'Zatwierdź wdrożenie'
                )
            }
        }

        stage('Wdrożenie PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                dir('release') {
                    ansiblePlaybook(
                        installation: 'ansible',
                        playbook: 'wdrozenie_portalu.yml',
                        inventory: 'inventory.yml',
                        limit: 'prod',
                        credentialsId: 'jenkins_deploy_key',
                        colorized: true
                    )
                }
            }
        }

        stage('Testy PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                sh '''
                    set -e
                    OK=0

                    for i in 1 2 3 4 5; do
                        if curl --resolve www.bensz.lan:80:192.168.60.13 \
                            -fsS http://www.bensz.lan/ \
                            -o /tmp/portal-prod.html; then

                            grep -q "Dawid Bensz" /tmp/portal-prod.html

                            test "$(curl --resolve www.bensz.lan:80:192.168.60.13 \
                                -fsS http://www.bensz.lan/health)" = "OK"

                            curl --resolve www.bensz.lan:80:192.168.60.13 \
                                -fsS http://www.bensz.lan/version.json \
                                -o /tmp/portal-prod-version.json

                            python3 -c "import json; d=json.load(open('/tmp/portal-prod-version.json')); assert d['build']=='${WERSJA}'"

                            curl --resolve www.bensz.lan:80:192.168.60.13 \
                                -fsS http://www.bensz.lan/srodowisko.json \
                                | grep -q PROD

                            OK=1
                            break
                        fi

                        echo "Próba $i nieudana. Ponawiam..."
                        sleep 5
                    done

                    test "$OK" = "1"
                '''
            }
        }
    }

    post {
        failure {
            emailext(
                to: 'dw220105@gmail.com',
                subject: "Błąd Jenkins: ${env.JOB_NAME} - build ${env.BUILD_NUMBER}",
                body: """Wykonanie potoku zakończyło się błędem.

Zadanie: ${env.JOB_NAME}
Build: ${env.BUILD_NUMBER}
Środowisko: ${params.SRODOWISKO}

Log wykonania:
${env.BUILD_URL}console
"""
            )
        }
    }
}