## Solution 

### Problem Statement :

- Create a Jenkins Pipeline that will kick start the CI process if a commit is made.
- Add a Stage in pipeline to perform code quality analysis.
- Add a Stage in pipeline to perform code coverage analysis.
- Add a Stage in pipeline to generate report for code quality & analysis.
- Add a Stage to publish your artefacts on to artifact repository.

### Solution :

Step 1 : To create a Pipeline Job, and when we freshly setup Jenkins need to install Jenkins Pipeline plugin from Manage Plugin.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/pipelinePlugin.png" width="750"></kbd>
</div>

Step 2 : Then coming to Jenkins Dashboard we click on New Item, and give a name to CI pipeline Job "Salary-Java-Application-CI" and then Click OK.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/job.png" height="450" width="750"></kbd>
</div>

Step 3 : Till now we should have configured our own "tools" which are setup on our server machine : Java and Maven

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/tool1.png" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/tool2.png" height="250" width="750"></kbd>
</div>
<br />

Step 4.1 : Setup [nexus](https://help.sonatype.com/repomanager3/installation/installation-methods) on your machine and create your first repository and configure the repository configurations and credentials in Jenkins.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/crenexus.png" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/nexusconf.png" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/nexusArtifactUploader.png" width="750"></kbd>
</div>
<br />

Step 4.2 : Add Nexus Repository Manager’s user credentials in Jenkins. Go to **Dashboard > Credentials > System > Global credentials (unrestricted)**, as shown below.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/cred.png" height="450" width="750"></kbd>
</div>
<br />

Step 4.3 : Now, create pipeline syntax using snippet generator and configure the configuration of your nexus repository.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/snip.png" height="450" width="750"></kbd>
</div>
<br />

Step 5 : Install "Warning Next Gen Plugin" to publish our reports on the dashboard.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/warningPlugin.png" width="750"></kbd>
</div>
<br />

Step 6 : Now configuring our Pipeline Job with all the mention steps in the problem statement.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/jobconf.png" height="450" width="750"></kbd>
</div>
<br />

6.1: Initialize Project: In this step we setting up "Choice Parameter" plugin for the branch selection b/w "salary-update" and "master", which gives us option to build our job with build parameters. Along with this we have created a dummy stage.
```bash
pipeline {
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }
  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }
  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
  } 
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.1.png" height="450" width="750"></kbd>
</div>
<br />

6.2: Clone Code: In this step we are creating a stage to clone our code onto our workspace.
```bash
pipeline {
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }
  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }
  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }

    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }
  } 
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.2.png" height="450" width="750"></kbd>
</div>
<br />

6.3: Clean existing artifacts from workspace: In this step we create a stage to clear the previous build means delete your previously created "target" directory.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }
    }
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.3.png" height="450" width="750"></kbd>
</div>
<br />

6.4: Build the code: Now we are introducing a stage to take the compiled code and package it in its distributable format, such as a JAR.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.4.png" height="450" width="750"></kbd>
</div>
<br />

6.5: Perform Checkstyle check: At this step we are performing sheck to make sure code is written according to coding standards
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Checkstyle') {
      steps {
        dir('salaryv2') {
          sh 'mvn checkstyle:checkstyle'
        }    
      }
    }  
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.5.png" height="450" width="750"></kbd>
</div>
<br />

6.6: Perform PMD check: Now check will be applied to analyze code for anamolies such as unused variables, empty catch blocks, unnecessary object creation, and so forth.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Checkstyle') {
      steps {
        dir('salaryv2') {
          sh 'mvn checkstyle:checkstyle'
        }    
      }
    }

    stage ('PMD') {
      steps {
        dir('salaryv2') {
          sh 'mvn pmd:pmd'
        }
      }
    }     
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.6.png" height="450" width="750"></kbd>
</div>
<br />

6.7: Perform Find-bugs check: This check is performed to perform static analysis to look for bugs in Java code.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Checkstyle') {
      steps {
        dir('salaryv2') {
          sh 'mvn checkstyle:checkstyle'
        }    
      }
    }

    stage ('PMD') {
      steps {
        dir('salaryv2') {
          sh 'mvn pmd:pmd'
        }
      }
    }

    stage ('Find-Bugs') {
      steps {
        dir('salaryv2') {
          sh 'mvn findbugs:findbugs'
        }
      }
    }   
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.7.png" height="450" width="750"></kbd>
</div>
<br />

6.8: Perform Sonar scan: This check is performed to perform static analysis check on code using sonarqube.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Checkstyle') {
      steps {
        dir('salaryv2') {
          sh 'mvn checkstyle:checkstyle'
        }    
      }
    }

    stage ('PMD') {
      steps {
        dir('salaryv2') {
          sh 'mvn pmd:pmd'
        }
      }
    }

    stage ('Find-Bugs') {
      steps {
        dir('salaryv2') {
          sh 'mvn findbugs:findbugs'
        }
      }
    }

    stage ('Sonar Test') {
      steps {
        dir('salaryv2') {
          sh 'mvn sonar:sonar'
        }
      }
    }
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.8.png" height="450" width="750"></kbd>
</div>
<br />

6.9: Perform complete static code analysis, but parallely
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Analysing Commit Scanning') {
      steps {
        dir('salaryv2') {
          sh 'mvn test'
          echo 'Commit Scanning competed'
        }    
      }
    }
    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Static Code Analysis') {
      parallel {
        stage('Checkstyle') {
          steps {
            dir('salaryv2') {
              sh 'mvn checkstyle:checkstyle'
            }    
          }
        }

        stage ('PMD') {
          steps {
            dir('salaryv2') {
              sh 'mvn pmd:pmd'
            }
          }
        }

        stage ('Find-Bugs') {
          steps {
            dir('salaryv2') {
              sh 'mvn findbugs:findbugs'
            }
          }
        }

        stage ('Sonar Test') {
          steps {
            dir('salaryv2') {
              sh 'mvn sonar:sonar'
            }
          }
        }
      }
    }     
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.9.png" height="450" width="750"></kbd>
</div>
<br />

6.10: Perform Code test analysis: This will be done over the code to perform code-coverage and generate surefire-reports.
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Analysing Commit Scanning') {
      steps {
        dir('salaryv2') {
          sh 'mvn test'
          echo 'Commit Scanning competed'
        }    
      }
    }
    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Static Code Analysis') {
      parallel {
        stage('Checkstyle') {
          steps {
            dir('salaryv2') {
              sh 'mvn checkstyle:checkstyle'
            }    
          }
        }

        stage ('PMD') {
          steps {
            dir('salaryv2') {
              sh 'mvn pmd:pmd'
            }
          }
        }

        stage ('Find-Bugs') {
          steps {
            dir('salaryv2') {
              sh 'mvn findbugs:findbugs'
            }
          }
        }

        stage ('Sonar Test') {
          steps {
            dir('salaryv2') {
              sh 'mvn sonar:sonar'
            }
          }
        }
      }
    }
     
    stage ('Code Test Analysis') {
      parallel {
        stage ('Code Coverage') {
          steps {
            dir('salaryv2') {
              sh 'mvn cobertura:cobertura'
            }
          }
        }
      
        stage ('Test Report') {
          steps {
            dir('salaryv2') {
              sh 'mvn surefire-report:report'
            }
          }
        }
      }    
    }
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.10.png" height="450" width="750"></kbd>
</div>
<br />

6.11: Publish the generated artifact to Nexus
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Analysing Commit Scanning') {
      steps {
        dir('salaryv2') {
          sh 'mvn test'
          echo 'Commit Scanning competed'
        }    
      }
    }
    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Static Code Analysis') {
      parallel {
        stage('Checkstyle') {
          steps {
            dir('salaryv2') {
              sh 'mvn checkstyle:checkstyle'
            }    
          }
        }

        stage ('PMD') {
          steps {
            dir('salaryv2') {
              sh 'mvn pmd:pmd'
            }
          }
        }

        stage ('Find-Bugs') {
          steps {
            dir('salaryv2') {
              sh 'mvn findbugs:findbugs'
            }
          }
        }

        stage ('Sonar Test') {
          steps {
            dir('salaryv2') {
              sh 'mvn sonar:sonar'
            }
          }
        }
      }
    }
     
    stage ('Code Test Analysis') {
      parallel {
        stage ('Code Coverage') {
          steps {
            dir('salaryv2') {
              sh 'mvn cobertura:cobertura'
            }
          }
        }
      
        stage ('Test Report') {
          steps {
            dir('salaryv2') {
              sh 'mvn surefire-report:report'
            }
          }
        }
      }    
    }
    stage ('Publishing Artifacts') {
      steps {
        dir ('salaryv2') {
            nexusArtifactUploader artifacts: [
              [
                artifactId: 'salary', 
                classifier: '', 
                file: 'target/salary-0.0.1-SNAPSHOT.jar', 
                type: 'jar'
              ]
          ], 
          credentialsId: 'nexus', 
          groupId: 'com.opstree.salary', 
          nexusUrl: '18.117.246.210:8081', 
          nexusVersion: 'nexus3', 
          protocol: 'http', 
          repository: 'microservice-snapshot', 
          version: '0.0.1-SNAPSHOT'
        }
      }
    } 
  }
}
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/step6.11.png" height="450" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/snip2.png" height="450" width="750"></kbd>
</div>
<br />

6.12: Perform post build actions to view generated reports
```bash
pipeline {
  
  agent 'any'
  tools {
    jdk 'jdk-11'
    maven 'mvn'
  }

  parameters {
    choice(
      name: 'Branch',
      choices: ['salary-update', 'master'],
      description: 'Choose Branch'
    )
  }

  stages {
    stage('Intializing the project') {
      steps {
        echo 'Welcome to Opstree Labs' 
      }
    }
    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }

    stage('Analysing Commit Scanning') {
      steps {
        dir('salaryv2') {
          sh 'mvn test'
          echo 'Commit Scanning competed'
        }    
      }
    }
    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }

    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
    stage('Static Code Analysis') {
      parallel {
        stage('Checkstyle') {
          steps {
            dir('salaryv2') {
              sh 'mvn checkstyle:checkstyle'
            }    
          }
        }

        stage ('PMD') {
          steps {
            dir('salaryv2') {
              sh 'mvn pmd:pmd'
            }
          }
        }

        stage ('Find-Bugs') {
          steps {
            dir('salaryv2') {
              sh 'mvn findbugs:findbugs'
            }
          }
        }
      }
    }
     
    stage ('Code Test Analysis') {
      parallel {
        stage ('Code Coverage') {
          steps {
            dir('salaryv2') {
              sh 'mvn cobertura:cobertura'
            }
          }
        }
      
        stage ('Test Report') {
          steps {
            dir('salaryv2') {
              sh 'mvn surefire-report:report'
            }
          }
        }
      }    
    }
    stage ('Publishing Artifacts') {
      steps {
        dir ('salaryv2') {
            nexusArtifactUploader artifacts: [
              [
                artifactId: 'salary', 
                classifier: '', 
                file: 'target/salary-0.0.1-SNAPSHOT.jar', 
                type: 'jar'
              ]
          ], 
          credentialsId: 'nexus', 
          groupId: 'com.opstree.salary', 
          nexusUrl: '18.117.246.210:8081', 
          nexusVersion: 'nexus3', 
          protocol: 'http', 
          repository: 'microservice-snapshot', 
          version: '0.0.1-SNAPSHOT'
        }
      }
    } 
  }
     
  post {
    always {
      step([$class: 'CoberturaPublisher', autoUpdateHealth: false, autoUpdateStability: false, coberturaReportFile: '**/coverage.xml', failUnhealthy: false, failUnstable: false, maxNumberOfBuilds: 0, onlyStable: false, sourceEncoding: 'ASCII', zoomCoverageChart: false])
      junit testResults: '**/target/surefire-reports/TEST-*.xml'
      recordIssues enabledForFailure: true, tools: [mavenConsole(), java(), javaDoc()]
      recordIssues enabledForFailure: true, tool: checkStyle()
      recordIssues enabledForFailure: true, tool: findBugs()
      recordIssues enabledForFailure: true, tool: pmdParser(pattern: '**/target/pmd.xml ')
    }
  }
}
```

#### Here are multiple snapshots of Tests Reports

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/check.png" height="450" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/pmd.png" height="450" width="750"></kbd>
</div>
 
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/cober.png" height="450" width="750"></kbd>
</div>
