pipeline{
 agent any
 
 tools {
       maven 'Maven'
       }
       
   stages{
     stage('checkout'){
     steps{
     git branch:'main',
     url:'https://github.com/Kavya-s-h/simplemaven.git'
     }
     }
     
     stage('compile'){
     steps{
     sh 'mvn compile'
     }
     }
     
     stage('Test'){
     steps{
     sh 'mvn test'
     }
     }
     
     stage('Package'){
     steps{
     sh 'mvn package'
     }
     }
     }
     
     post {
      success{
       echo 'Build successful!'
       }
       
       failure {
       echo 'build failed'
       
       }
       }
       }
     
         
