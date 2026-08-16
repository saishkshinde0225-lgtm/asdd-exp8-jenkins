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
                echo 'Building application...'
                powershell 'if (Test-Path index.html) { Write-Host "Application file found successfully." } else { exit 1 }'
            }
        }

        stage('Deploy') {
            steps {
                powershell '''
                    $deployPath = "C:\\ASDD-EXP8-DEPLOYED"

                    if (Test-Path $deployPath) {
                        Remove-Item $deployPath -Recurse -Force
                    }

                    New-Item -ItemType Directory -Path $deployPath | Out-Null
                    Copy-Item "index.html" "$deployPath\\index.html"

                    Write-Host "Application deployed successfully."
                    Write-Host "Deployment path: $deployPath"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                powershell '''
                    if (Test-Path "C:\\ASDD-EXP8-DEPLOYED\\index.html") {
                        Write-Host "Deployment verification successful."
                    } else {
                        Write-Host "Deployment verification failed."
                        exit 1
                    }
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployment completed successfully.'
        }
        failure {
            echo 'Application deployment failed.'
        }
    }
}