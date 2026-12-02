node('built-in') 
   {
      stage('Continous download_test') 
      {
        git 'https://github.com/koddas/war-web-project.git'
      }
      stage('Continous build_test') 
      {
        sh '/opt/maven/apache-maven-3.9.16/bin/mvn package'
      }
   }
