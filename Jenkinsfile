pipeline {
    agent any
    
    tools {
        maven 'M310'
    }

    stages {
        stage('Echo Version'){
            steps {
                sh 'echo Print Maven Version'
                sh 'mvn -version'
            }
        }
        
        stage('Build') {
            steps {
                // Get some code from a GitHub repository
                //  git branch: 'main', changelog: false, poll: false, url: 'https://github.com/kksingh07/jenkins-hello-world.git'

                // Run mvn package CMD
                sh 'mvn clean package -DskipTests=true'
            }
            }
			
		stage ('Unit Test'){
		    steps {
			    sh 'mvn test'
				}
			}
        }
    }

