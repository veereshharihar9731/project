
pipeline {
    agent none

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Build') {
            agent {
                label 'build-agent'
            }

            steps {
                echo 'Starting Build Stage'

                checkout scm

                sh '''
                    echo "Checking application source"
                    test -f application/index.html

                    mkdir -p dist

                    cp application/index.html dist/index.html

                    echo "Build completed successfully" > dist/build-info.txt

                    echo "Build output:"
                    ls -l dist
                '''

                stash name: 'website-files',
                      includes: 'dist/**'

                archiveArtifacts artifacts: 'dist/**',
                                 fingerprint: true

                echo 'Build completed'
            }
        }

        stage('Test') {
            agent {
                label 'test-agent'
            }

            steps {
                echo 'Starting Test Stage'

                unstash 'website-files'

                sh '''
                    echo "Checking deployment files"

                    test -f dist/index.html
                    test -f dist/build-info.txt

                    grep -q "Middleware Operations Dashboard" dist/index.html

                    echo "All tests passed successfully"
                '''

                echo 'Testing completed'
            }
        }

        stage('Deploy') {
            agent {
                label 'deploy-agent'
            }

            steps {
                echo 'Starting Deployment Stage'

                unstash 'website-files'

                sh '''
                    cp -r dist/. /usr/share/nginx/html/

                    chmod -R a+rX /usr/share/nginx/html/

                    echo "Deployment completed"
                    ls -l /usr/share/nginx/html
                '''

                echo 'Website deployed to Nginx'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}