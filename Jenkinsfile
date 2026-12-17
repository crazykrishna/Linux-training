pipeline {
	agents any 
	
	stages {
	
		stage ('Checkout') {
			steps {
				echo 'Fetching Github Repository....'
				git branch: 'main',
				url: 'https://github.com/crazykrishna/Linux-training.git'
			}
		}
		
		stage ('Validate') {
			steps {
				sh '''
				
				echo "Checking Project Files...."

				test -f index.html
				test -f style.html
				test -f script.js

				echo "All required files exits"
				
				'''
			}
		}
		stage ('Deploy'){
			steps {
				sh '''
				echo "Deploying Website..."
				
				mkdir -p /tmp/linux-training
				
				cp index.html style.html script.js /tmp/linux-training

				echo "Deployment Completed ! "
				'''
			}			
		}
	}

	post {
		success {
			echo "CI/CD Pipeline Successful!"
		}

		failure {
			echo "CI/CD Pipeline Failed !"
		}
	}
}
