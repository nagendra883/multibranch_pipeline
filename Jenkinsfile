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

       stage('Continous deployment') 
      {
        sh 'scp /var/lib/jenkins/workspace/ScriptedPipeline/target/wwp-1.0.0.war  root@10.152.79.205:/opt/tomcat/webapps/qaenv.war'
      }

   }
