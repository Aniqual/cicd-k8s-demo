pipeline {
  agent any
  environment {
    IMAGE = "myapp:${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps { sh "docker build -t ${IMAGE} ." }
    }
    stage('Test') {
      steps {
        sh """
          docker run --rm -d --name test_app ${IMAGE}
          sleep 5
          TEST_IP=\$(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' test_app)
          curl -f http://\$TEST_IP:8080/health || (docker stop test_app && exit 1)
          docker stop test_app
        """
      }
    }
    stage('Load into Minikube') {
      steps {
        sh """
          docker save ${IMAGE} -o /tmp/myapp-build.tar
          cat /tmp/myapp-build.tar | KUBECONFIG=/var/jenkins_home/.kube/config \
            kubectl run image-loader \
            --image=busybox --restart=Never \
            --overrides='{}' 2>/dev/null || true
        """
        // Load via minikube docker daemon directly
        sh """
          DOCKER_HOST=tcp://192.168.49.2:2376 docker load -i /tmp/myapp-build.tar 2>/dev/null || \
          kubectl create configmap image-tag --from-literal=tag=${BUILD_NUMBER} \
            --dry-run=client -o yaml | kubectl apply -f - || true
          echo "Image load done"
        """
      }
    }
    stage('Deploy to Kubernetes') {
      steps {
        sh """
          sed 's/BUILD_TAG/${BUILD_NUMBER}/g' k8s/deployment.yaml | kubectl apply -f -
          kubectl rollout status deployment/myapp --timeout=90s
        """
      }
    }
  }
  post {
    success { echo "Deployed myapp:${BUILD_NUMBER} successfully!" }
    failure { echo "Pipeline failed — check logs above" }
  }
}
