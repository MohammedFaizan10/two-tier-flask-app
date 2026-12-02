@Library('jenkins-shared-my-libraries') _
pipeline{
    agent {label "dev"};
    stages{
        stage("Code"){
           steps{
               script{
                   clone("https://github.com/MohammedFaizan10/two-tier-flask-app.git","master");
               }
           } 
        }
        stage("Trivy File System Scan"){
            steps{
                script{
                    trivy();
                }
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
                script{
                        docker_push("dockerhubcreds","my-app");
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
         emailext(
             subject: "Build Successful",
             body: "Good News , Your Build was Successful!",
             to:'mfaizan070707@gmail.com'
             )
    }
    failure{
         emailext(
             subject: "Build failure",
             body: "Bad News , Your Build Failed !",
             to:'mfaizan070707@gmail.com'
             )
    }
}
}
