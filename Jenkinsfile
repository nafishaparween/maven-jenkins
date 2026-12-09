pipeline{
	tools{jdk 'Win_JAVA_HOME'
			maven 'Win_M2_HOME'
	
	}
	agent {
        label 'myWindowsSlave'
    }
	stages{
			stage('checkout')
				{
					steps{
						git 'https://github.com/nafishaparween/maven-jenkins.git'
						}
				}
		stage('Clean') {
            steps {
                bat 'mvn clean'
            }
        }
			stage('compile')
			{
				steps{
						bat 'mvn compile'
				}
			}
			stage('test')
			{
				steps{
						bat 'mvn test'
				}
			}
    stage('package')
			{
				steps
        {
						bat 'mvn package'
				}
			}
    stage('install')
			{
				steps
        {
						bat 'mvn install'
				}
			}

// 		stage('Deploy') {
//     steps {
//         sh '''
//             echo "Copying JAR to Tomcat EC2..."

//            scp -i /home/ec2-user/.ssh/id_rsa \
//                     target/app-2.7.jar \
//                     ec2-user@15.252.140.184:/home/ec2-user/tomcat/webapps/

//             echo "JAR copied successfully!"
//         '''
//     }
// }
			}
}
