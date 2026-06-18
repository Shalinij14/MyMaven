pipeline {
	agent any
	
	tools{
		maven 'Maven'
	}
	
	stages{
		stage('Checkout'){
		steps{
		
		git branch:'master', url:'https://github.com/Shalinij14/MyMaven.git'
	}
	}
	
	stage('Build'){
	steps{
	sh 'mvn clean package'
	}}
	
	stage('Test'){
	steps{
	sh 'mvn test'}
	}
	
	stage('Run Application'){
	steps{
	sh 'java -jar target/MyMaven-1.0-SNAPSHOT.jar'
	}
	}
	}
	
	post{
	success{
	echo 'Build and deployment successful'
	}
	failure{
	echo 'build failure'
	}
	}
	}
	
	
