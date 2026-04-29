pipeline {
    agent any

parameters {
	choice)
	name: 'BROWSER',
	choice: ['chrome', 'edge', 'firefox'],
	description: 'Select the browser to run tests on'
	)
	choice)
	name: 'ENVIRONMENT',
	choice: ['chrome', 'edge', 'firefox'],
	description: 'Select the browser to run tests on'
	)
        }

    tools {
        jdk 'java_JDK'
        maven 'MAVEN'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git url: 'https://github.com/nextgentestingacademy/ITV-Maven-Batch703.git',
                    branch: 'main'
            }
        }

        stage('Build & Test') {
            steps {
                bat "mvn clean test -Dbrowser=${params.BROWSER} -Denvironment=${params.ENVIRONMENT}"
            }
        }
    }
}