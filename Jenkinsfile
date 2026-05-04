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
        sh "docker save ${IMAGE} -o /tmp/${IMAGE}.tar"
        sh "kubectl cp /tmp/${IMAGE}.tar kube-system/\$(kubectl get pods -n kube-system -l component=etcd -o jsonpath='{.items[0].metadata.name}'):/tmp/ 2>/dev/null || true"
        sh """
          minikube ssh "docker load -i /tmp/${IMAGE}.tar" 2>/dev/null || \
          minikube image load /tmp/${IMAGE}.tar --daemon=false 2>/dev/null || \
          echo "Image load attempted"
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
