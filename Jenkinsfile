pipeline {
  agent any
  tools { 
        maven 'Maven_3_8_4'  
    }
  environment {
    SEMGREP_APP_TOKEN = credentials('SEMGREP_APP_TOKEN')
  }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {     
                sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=demobugapp_demobugapp -Dsonar.organization=demobugapp -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=02d6d9a476e6ca63d4cc97ccbf53aac3f3900c12'
                        }
        } 
      stage('Semgrep-Scan') {
      steps {
        sh '''
          python3 -m venv .semgrep-venv
          . .semgrep-venv/bin/activate
          pip install --quiet semgrep
          semgrep ci --code --oss-only --timeout 30 --max-target-bytes 1000000 --max-memory 4000 --jobs 2
        '''
      }
    }
  }
}
