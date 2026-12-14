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
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t vyshnavisharma4/demoapp:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'U',
                    passwordVariable: 'P'
                )]) {
                    sh '''
                        echo "$P" | docker login -u "$U" --password-stdin
                        docker push vyshnavisharma4/demoapp:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    export KUBECONFIG=/var/lib/jenkins/.kube/config
                    /snap/bin/kubectl apply -f k8s/deploy.yaml
                    /snap/bin/kubectl rollout restart deployment/demoapp
                    /snap/bin/kubectl rollout status deployment/demoapp
                '''
            }
        }
    }
}
