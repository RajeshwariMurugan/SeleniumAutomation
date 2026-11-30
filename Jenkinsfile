
pipeline {

    agent any

    stages {

        // STEP 1: Get code from GitHub
        stage('Checkout') {
            steps {
                echo 'Getting code from GitHub'
                checkout scm
            }
        }

        // STEP 2: Execute Selenium Tests
        stage('Maven Build') {
            steps {
                echo 'Executing Selenium Automation'
                bat 'mvn clean test'
            }
        }

    }

    // STEP 3: Post Execution
    post {

        always {

            echo 'Publishing Test Results'

            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'

            echo 'Automation Execution Completed'
        }

        // STEP 4: SUCCESS EMAIL
        success {

            emailext(
                to: 'YOUR_EMAIL@gmail.com',
                subject: "SUCCESS: Selenium Build #${BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:green;">
                        Selenium Automation SUCCESS
                    </h2>

                    <p>Project: ${JOB_NAME}</p>

                    <p>Build Number: ${BUILD_NUMBER}</p>

                    <p>Status: SUCCESS</p>

                    <p>All test cases executed successfully.</p>

                    <a href="${BUILD_URL}">
                        Click here to view Jenkins Build
                    </a>
                """
            )
        }

        // STEP 5: FAILURE EMAIL
        failure {

            emailext(
                to: 'rajeshwarimp1830@gmail.com',
                subject: "FAILURE: Selenium Build #${BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:red;">
                        Selenium Automation FAILED
                    </h2>

                    <p>Project: ${JOB_NAME}</p>

                    <p>Build Number: ${BUILD_NUMBER}</p>

                    <p>Status: FAILURE</p>

                    <p>Please check Jenkins Console Output.</p>

                    <a href="${BUILD_URL}">
                        Click here to view Jenkins Build
                    </a>
                """
            )
        }
    }
}
