pipeline{
    agent {label "dev"};
    stages{
        stage("Code"){
           steps{
               git url: "https://github.com/MohammedFaizan10/two-tier-flask-app.git", branch: "master"
           } 
        }
        stage("Trivy File System Scan"){
            steps{
                sh "trivy fs . -o results.json"
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t my-app ."
            }
        }
        stage("Test"){
            steps{
                echo "Developer test likh ke dega"
            }
        }
        stage('Push To DockerHub'){
            steps{
                withCredentials([usernamePassword(credentialsId:"dockerhubcreds",usernameVariable:"dockerhubuser",passwordVariable:"dockerhubpass")]){
                    sh "docker login -u ${env.dockerhubuser} -p ${env.dockerhubpass} "
                    sh "docker image tag my-app ${env.dockerhubuser}/my-app"
                    sh "docker push ${env.dockerhubuser}/my-app:latest"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f mysql flask-app || true
                    docker volume rm demo-cicd_mysql-data || true
                    docker compose up -d --build flask-app
                    docker update --memory 400m --memory-swap 800m mysql || true

                '''
            }
        }
    }
post{
    success{
         emailtext(
             subject: "Build Successful",
             body: "Good News , Your Build was Successful!",
             to:'mfaizan070707@gmail.com'
             )
    }
    failure{
         emailtext(
             subject: "Build failure",
             body: "Bad News , Your Build Failed !",
             to:'mfaizan070707@gmail.com'
             )
    }
}
}
