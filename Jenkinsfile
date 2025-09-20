pipeline {
  agent any

  // Auto-trigger via polling (e.g., every 5 minutes). Adjust as needed.
  triggers { pollSCM('H/5 * * * *') }

  // We’re not required to actually build or checkout for Task 1
  options { skipDefaultCheckout(true) }

  stages {

    stage('Build') {
      steps {
        echo 'TASK: Compile and package the application'
        echo 'TOOL: Apache Maven'
      }
    }

    stage('Unit and Integration Tests') {
      steps {
        echo 'TASK: Run unit tests and then integration tests to verify components together'
        echo 'TOOL: JUnit (unit) + Maven Surefire/Failsafe (integration)'
      }
    }

    stage('Code Analysis') {
      steps {
        echo 'TASK: Perform static code analysis to check code quality and standards'
        echo 'TOOL: SonarQube/SonarCloud Scanner'
      }
    }

    stage('Security Scan') {
      steps {
        echo 'TASK: Scan dependencies and code for known vulnerabilities'
        echo 'TOOL: OWASP Dependency-Check'
      }
    }

    stage('Deploy to Staging') {
      steps {
        echo 'TASK: Deploy build artifacts to a staging environment'
        echo 'TOOL: AWS CLI (to EC2) or Jenkins SSH Agent'
      }
    }

    stage('Integration Tests on Staging') {
      steps {
        echo 'TASK: Execute integration/end-to-end tests against staging'
        echo 'TOOL: Newman (Postman CLI)'
      }
    }

    stage('Deploy to Production') {
      steps {
        echo 'TASK: Deploy approved artifacts to the production environment'
        echo 'TOOL: AWS CLI (to EC2) or Jenkins SSH Agent'
      }
    }
  }

  post {
    always {
      echo 'Part 1 – Task 1 pipeline (theoretical) completed'
    }
  }
}
