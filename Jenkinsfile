
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checkout successful'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    mkdir -p build
                    cp app.py build/app.py
                    python3 -m py_compile build/app.py
                '''
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 -m unittest -v'
                echo 'All tests passed'
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh '''
                    mkdir -p /var/lib/jenkins/staging-demo
                    cp build/app.py /var/lib/jenkins/staging-demo/app.py
                    python3 /var/lib/jenkins/staging-demo/app.py
                '''
                archiveArtifacts artifacts: 'build/app.py'
                echo 'Staging deployment successful'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully'
        }
        failure {
            echo 'CI/CD Pipeline failed'
        }
    }
}

