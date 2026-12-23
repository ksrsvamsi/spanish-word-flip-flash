pipeline {
    agent any

    options {
        ansiColor('xterm')
    }

    stages {
        stage('build') {
            agent {
                docker {
                    image 'node:22-alpine'
                    reuseNode true
                }
            }
            steps {
                sh 'node -v && npm -v'
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('test') {
            parallel {
                stage('unit tests') {
                    agent {
                        docker {
                            image 'node:22-alpine'
                            reuseNode true
                        }
                    }
                    steps {
                        // --no-install: fail clearly instead of downloading another vitest
                        sh 'npx --no-install vitest run --reporter=verbose'
                    }
                }
                stage('integration tests'){
                    agent {
                        docker {
                            image 'mcr.microsoft.com/playwright:v1.54.2-jammy'
                            reuseNode true
                        }
                    }
                    steps {
                        sh 'npx playwright test'
                    }
                }
            }
        }

        stage('deploy') {
            agent {
                docker {
                    image 'alpine'
                    reuseNode true
                }
            }
            steps {
                echo 'Mock deployment was successful!'
            }
        }

        stage('e2e') {
            agent {
                        docker {
                            image 'mcr.microsoft.com/playwright:v1.54.2-jammy'
                            reuseNode true
                        }
                    }
                    environment {
                        E2E_BASE_URL = 'https://spanish-cards.netlify.app/'
                    }
                    steps {
                        sh 'npx playwright test'
                    }
                    post {
                        always {
                            publishHTML([
            allowMissing: false,            // fail the step if the report folder is missing
            alwaysLinkToLastBuild: true,    // job page always links to the latest report
            keepAll: true,                  // keep a report for every build, not just the last
            reportDir: 'reports-e2e/html',  // folder Playwright writes the HTML report to
            reportFiles: 'index.html',      // the main page of the report
            reportName: 'Playwright E2E Report',  // link name shown in Jenkins
            reportTitles: '',
            useWrapperFileDirectly: true
        ])
        junit stdioRetention: 'ALL', testResults: 'reports-e2e/junit.xml'
                        }
                    }
        }
    }
}