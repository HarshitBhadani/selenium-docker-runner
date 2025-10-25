pipeline{
    
    agent {
    	label 'windows'
    }

    stages{
        stage('Bring Grid Up'){
            steps{
                bat "docker-compose up"
            }
        }

        stage('Bring Grid Down'){
            steps{
                bat "docker-compose down"
            }
        }

    }

}