pipeline {
    agent any

    tools {
        nodejs "node 20" 
        dockerTool 'docker' // Cambiado al nombre exacto que sugiere Jenkins
    }

    stages {
        stage('Construir Imagen Docker') {
            steps {
                sh 'docker build -t hola-mundo-node:latest .'
            }
        }

        stage('Ejecutar Contenedor Node.js') {
            steps {
                sh '''
                    # Detener y eliminar cualquier contenedor previo
                    docker stop hola-mundo-node || true
                    docker rm hola-mundo-node || true

                    # Ejecutar el contenedor mapeándolo al puerto 3005 de tu PC
                    docker run -d --name hola-mundo-node -p 3005:3000 hola-mundo-node:latest
                '''
            }
        }
    }
}
