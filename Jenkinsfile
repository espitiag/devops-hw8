
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Tools') {
            steps {
                sh 'java -version'
                sh 'git --version'
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        set +x
                        SETTINGS=$(mktemp)
                        trap 'rm -f "$SETTINGS"' EXIT

                        cat > "$SETTINGS" <<'EOF'
<settings>
    <servers>
        <server>
            <id>nexus</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASS}</password>
        </server>
    </servers>
</settings>
EOF

                        ./mvnw -s "$SETTINGS" deploy:deploy-file \
                            -Dfile=target/spring-boot-complete-0.0.1-SNAPSHOT.jar \
                            -DpomFile=pom.xml \
                            -DrepositoryId=nexus \
                            -Durl=http://nexus:8081/repository/maven-snapshots/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Nexus upload successful!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
