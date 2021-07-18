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

Step 3 : Now configuring our Pipeline Job with all the mention steps in the problem statement :

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/jobconf.png" height="450" width="750"></kbd>
</div>

3.1: Initialize Project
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


3.2: Clone Code

```bash    
    stage('Cloning code') {
      steps {
        git branch: "${params.Branch}", url: 'https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git'
      }
    }
```

3.3: Perform code scan on clonned code

```bash
    stage('Analysing Commit Scanning') {
      steps {
        dir('salaryv2') {
          sh 'mvn test'
          echo 'Commit Scanning competed'
        }    
      }
    }
```

3.4: Clean existing artifacts from workspace
```bash
    stage('Clean Previous Builds') {
      steps {
          dir('salaryv2') {
                sh 'mvn clean'
                echo 'Cleaned previous Build'
            }    
        }
      }
```

3.5: Build the code
```bash
    stage('Building Code') {
      steps {
        dir('salaryv2') {
          sh 'mvn -Dmaven.test.failure.ignore=true package'
          echo 'Build complited'
        }
      }
    }
```
3.6: Perform Checkstyle check to make sure code is written according to coding standards
```bash
    stage('Checkstyle') {
      steps {
        dir('salaryv2') {
          sh 'mvn checkstyle:checkstyle'
        }    
      }
    }
```

3.7: Perform PMD check to analyze code for anamolies such as unused variables, empty catch blocks, unnecessary object creation, and so forth.
```bash
    stage ('PMD') {
      steps {
        dir('salaryv2') {
          sh 'mvn pmd:pmd'
        }
      }
    }
```

3.8: Perform Find-bugs check to perform static analysis to look for bugs in Java code
```bash
    stage ('Find-Bugs') {
      steps {
        dir('salaryv2') {
          sh 'mvn findbugs:findbugs'
        }
      }
    }
```


3.9: Perform static code analysis in a parallely
```bash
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
```

3.10: Perform Code test analysis over the code
```bash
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
```
3.11: Publish the generated artifact to Nexus
```bash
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
```

3.12: Perform post build actions to view generated reports
```bash     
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

3.13: Final Pipeline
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


### Now , lets discuss what all stages mean :
- Starting form the beginning, we have configured our own "tools" which are setup on our server machine : Java and Maven

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/tool1.png" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/tool2.png" height="250" width="750"></kbd>
</div>
<br />

 - Coming up we have defined "Choice Parameter" for the branch selection b/w "salary-update" and "master", which gives us option to build our job with build parameters.

 - Next we have, "Cloning Code" stage, which helps to clone our code onto our workspace.

 - Next "Analysing Commit Scanning".

 - Coming up, "Clean Previous Builds" stage, which clears the previous build means delete your previously created "target" directory.

 - Next, "Building Code" stage, take the compiled code and package it in its distributable format, such as a JAR.

 - Then we have, "Static Code Analysis" which brings Checkstyle, PMD, and FindBugs checks of our code.
 
 - Next, "Code Test Analysis" which perform code-coverage and surefire-reports.

 - After this we publish the packaged the JAR into our Nexus Repository in "Publishing the Artifact" Stage, for this we need to install "Nexus Artifact Publisher" Plugin. Setup [nexus](https://help.sonatype.com/repomanager3/installation/installation-methods) on your machine and create your first repository and configure the repository configurations and credentials in Jenkins.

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

- Add Nexus Repository Manager’s user credentials in Jenkins. Go to **Dashboard > Credentials > System > Global credentials (unrestricted)**, as shown below :
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/cred.png" height="450" width="750"></kbd>
</div>
<br />

- Now, create pipeline syntax using snippet generator and configure the configuration of your nexus repository :
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/snip.png" height="450" width="750"></kbd>
</div>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/snip2.png" height="450" width="750"></kbd>
</div>
<br />

 - And finally post step, what all tests checks we have performed using "Warning Next Gen Plugin" we publish our reports on the dashboard.
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/warningPlugin.png" width="750"></kbd>
</div>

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

#### Here we can ensure our pipeline with setting up "Blue Ocean Plugin"

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/blue.png" height="450" width="750"></kbd>
</div>