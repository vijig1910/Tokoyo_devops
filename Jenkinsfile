pipeline {
    agent {label 'slave1'}
    stages {
        stage("code cloning") {
            steps {
                echo "code cloning"
            }
        }
        stage("code build") {
            steps {
                echo "build the code"
            }
        }
        stage("image build") {
            steps {
                echo "build the image"
            }
        }
        stage("push the image to hub") {
            steps {
                echo "image is pushed to docker hub"
            }
        }
        stage("deploy") {
            steps {
                echo "deploy images using K8s"
            }
        }
    }
}
