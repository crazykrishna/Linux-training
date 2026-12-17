pipeline {
	agent any 
	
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
				// sh '''
				
				// echo "Checking Project Files...."

				// test -f index.html
				// test -f style.html
				// test -f script.js

				// echo "All required files exits"
				
				// '''
				bat '''
                    if not exist index.html exit /b 1
                    if not exist style.css exit /b 1
                    if not exist script.js exit /b 1

                    echo All required files exist!
                '''
			}
		}
		stage ('Deploy'){
			steps {
				// sh '''
				// echo "Deploying Website..."
				
				// mkdir -p /tmp/linux-training
				
				// cp index.html style.html script.js /tmp/linux-training

				// echo "Deployment Completed ! "
				// '''
				bat '''
                    if not exist C:\\JenkinsDeployment mkdir C:\\JenkinsDeployment

                    copy /Y index.html C:\\JenkinsDeployment\\
                    copy /Y style.css C:\\JenkinsDeployment\\
                    copy /Y script.js C:\\JenkinsDeployment\\

                    echo Deployment completed!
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
