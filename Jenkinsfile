pipeline {
    // 1. Use a Docker Agent (Pre-configured with Maven)
    agent {
        docker { 
            image 'maven:3.9.6-eclipse-temurin-17' 
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }

    stages {
        stage('Build & Test') {
            steps {
                // Use credentials to simulate an authenticated build or API call
                withCredentials([
                    usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS'),
                    string(credentialsId: 'api-token', variable: 'API_KEY'),
                    sshUserPrivateKey(credentialsId: 'server-ssh-key', keyFileVariable: 'SSH_KEY'),
                    file(credentialsId: 'config-license-file', variable: 'LICENSE_PATH')
                ]) {
                    echo "Authenticated as: $USER"
                    sh 'mvn clean package -DskipTests'
                    echo "Using config file found at: $LICENSE_PATH"
                }
            }
        }

        // 2. Conditional Deployment for Staging (Non-main branches)
        stage('Deploy Staging') {
            when { not { branch 'main' } } 
            steps {
                echo "DEPLOYING TO STAGING"
                sh 'echo "Deploying branch: ${env.BRANCH_NAME}"'
            }
        }

        // 3. Conditional Deployment for Production (Main branch only)
        stage('Deploy Production') {
            when { branch 'main' }
            steps {
                echo "DEPLOYING TO PRODUCTION"
                sh 'echo "Final release for: ${env.BRANCH_NAME}"'
            }
        }
    }
}
