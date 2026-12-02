node('built-in') 
   {
      stage('Continous download') 
      {
        git 'https://github.com/koddas/war-web-project.git'
      }
      stage('Continous build') 
      {
        sh '/opt/maven/apache-maven-3.9.16/bin/mvn package'
      }
   }
