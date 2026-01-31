pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo '🌐 Checking out code from GitHub...'
                git branch: 'main', url: 'https://github.com/shiva-cosmic/jenkins-ci-cd-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo '🤖 Build stage (for static HTML, just a confirmation)...'
                sh 'ls -l'  // optional: list files as "build"
            }
        }

        stage('Test') {
            steps {
                echo '✅ Test stage (optional HTML check)...'
                // Example: check index.html exists
                sh '''
                if [ -f index.html ]; then
                    echo "HTML file exists ✅"
                else
                    echo "HTML file missing ❌"
                    exit 1
                fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo '☁️ Deploying to demo folder...'
                // Example: copy to a local folder simulating deploy
                sh '''
                mkdir -p /tmp/jenkins-demo-deploy
                cp index.html /tmp/jenkins-demo-deploy/
                echo "Deployed to /tmp/jenkins-demo-deploy ✅"
                '''
            }
        }
    }
}

