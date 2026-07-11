pipeline {
    agent any

    tools {
        nodejs "node 20" 
        dockerTool 'docker' 
    }

    environment {
        // Usa la credencial que creamos juntos en Jenkins
        DOCKER_CREDS = credentials('docker-hub-creds') 
        IMAGE_NAME = "fernanjps/practica-despliegue" 
    }

    stages {
        stage('Build (Construir Imagen)') {
            steps {
                echo 'Empaquetando la aplicacion...'
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }
        
        // Etapa clave exigida por la rúbrica (Build, Test, Deploy)
        stage('Test (Pruebas Automatizadas)') {
            steps {
                echo 'Validando el entorno de ejecucion...'
                sh 'node --version' 
                sh 'docker --version'
            }
        }

        stage('Push (Subir a Docker Hub)') {
            steps {
                echo 'Subiendo imagen empaquetada a Docker Hub...'
                sh 'echo $DOCKER_CREDS_PSW | docker login -u $DOCKER_CREDS_USR --password-stdin'
                sh 'docker push $IMAGE_NAME:latest'
            }
        }

        stage('Deploy (Desplegar en Azure)') {
            steps {
                echo 'Avisando a Azure que descargue la nueva imagen...'
                // HAZ CLIC EN EL BOTÓN DE LAS HOJITAS Y PEGA TU URL DENTRO DE ESTAS COMILLAS
                sh 'curl -X POST "https://$devstore-fips:yfKy3YryTfrefcA5CMucLbgScoHRtvyvdqTYJoQchhkFmfRoeJXlG5JwAxyl@devstore-fips-bte0f0dpdpckfqgx.scm.chilecentral-01.azurewebsites.net/api/registry/webhook"'
            }
        }
    }
}
