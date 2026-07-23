pipeline {
    agent any
    stages {
        stage('run') {
            steps {
                echo 'Welcome to TechPro Education IT Bootcamp!'
                sh 'python3 --version'
                sh 'python3 pipeline.py'
                echo " We are done with Poll SCM."
            }
        }
    }
}
