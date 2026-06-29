pipeline {
    agent any

    environment {
        APP_NAME = 'my-devsecops-app'
    }

    options {
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Mengambil kode dari repo..."
                checkout scm
                sh 'echo "Branch: ${GIT_BRANCH}"'
                sh 'echo "Commit: ${GIT_COMMIT}"'
            }
        }

        stage('Build') {
            steps {
                echo "Simulasi build aplikasi..."
                sh 'echo "Build selesai untuk ${APP_NAME}"'
                // Ganti dengan: sh 'mvn clean package' untuk Java
                // Atau: sh 'npm ci && npm run build' untuk Node.js
            }
        }

        stage('Test') {
            steps {
                echo "Menjalankan test..."
                sh 'echo "Semua test lulus!"'
                // Ganti dengan: sh 'mvn test' untuk Java
                // Atau: sh 'npm test' untuk Node.js
            }
        }

        stage('Security Scan - Placeholder') {
            steps {
                echo "Security scan akan ditambahkan di Fase 3"
                sh 'echo "SAST, SCA, Secret Scan coming soon..."'
            }
        }

    }

    post {
        success {
            echo "Pipeline SUKSES! Build #${BUILD_NUMBER} selesai."
        }
        failure {
            echo "Pipeline GAGAL di Build #${BUILD_NUMBER}. Cek log!"
        }
        always {
            echo "Pipeline selesai dengan status: ${currentBuild.result}"
        }
    }
}