pipeline {
  agent any

  environment {
    APP_IMAGE = "simple-app:latest"
    APP_CONTAINER = "simple-app"
  }

  stages {
    stage('Build') {
      steps {
        echo "Building Docker image..."
        sh 'docker build -t ${APP_IMAGE} .'
      }
    }

    stage('Test') {
      steps {
        echo "Running tests inside a temporary container..."
        sh '''
          docker run --rm ${APP_IMAGE} /bin/sh -c "
            pip install --no-cache-dir pytest &&
            pytest test_app.py -q
          "
        '''
      }
    }

    stage('Deploy') {
      steps {
        echo "Deploying app container..."
        sh '''
          docker rm -f ${APP_CONTAINER} || true
          docker run -d --name ${APP_CONTAINER} -p 5000:5000 ${APP_IMAGE}
        '''
      }
    }
  }

  post {
    always {
      echo "Pipeline finished."
    }
  }
}
