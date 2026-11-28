pipeline {
    agent any

    options {
        skipStagesAfterUnstable()
    }

    tools {
        maven '3.9.11'
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                git branch: 'main', url: 'https://github.com/parimehta18/springboot-jenkins-midterm.git'
            }
        }

        stage('Build and Package') {
            steps {
                sh 'mvn --version'
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Deploy to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                                                  usernameVariable: 'NEXUS_USER',
                                                  passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
cat > settings.xml <<EOF
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF
mvn -B -s settings.xml deploy -DskipTests
rm -f settings.xml
'''
                }
            }
        }
    }

    post {
        always  { echo 'Pipeline finished.' }
        success { echo 'Build and deploy to Nexus successful!' }
        failure { echo 'Build failed!' }
    }
}
