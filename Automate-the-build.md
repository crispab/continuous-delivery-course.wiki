# Create your first Jenkins job
1. Create a freestyle project, `1-build`, with the following settings:
* Source Code Management: 
  * Git repo: `ssh://git@gitlab:22/developer/cd-course-sample.git`
  * Repository browser: select gitlab and URL as `http://localhost:8050/developer/cd-course-sample`, version 9.3.
* Build: add "Invoke top-level maven targets": `mvn clean install -U`
* Post-build Actions: Add "Publish JUnit test report" where Test report XMLs is `target/surefire-reports/*.xml`
2. Save, and click "Build Now". You should now enjoy a successful build and a generated test report.

# Automate the build
In Jenkins:
1. Goto Manage Jenkins/Manage Plugins/Available and install GitLab Plugin (choose to install without restart)
1. You may now, optionally, install the "Green Balls" plugin as well, since green balls are better than blue ones :-)
1. Goto job 1-build and, under Build Triggers:
  * Select "Build when change is pushed to GitLab"
  * In "Advanced..."
    * In "Filter branches by name", only allow the branch `master` to trigger a build
    * Generate a secret token, copy the token, then click on "Save"
    
In GitLab:
1. Goto the project cd-course-sample and select "Settings/Integrations"
1. Set URL to http://jenkins:8080/project/1-build, the secret token from Jenkins, no SSL verification
1. Choose "Add webhook" and then test the trigger by clicking on "Test"
1. You should now see a new build in Jenkins with a description "Started ​by ​GitLab ​push ​by ​Developer" (and where the ball now should turn green instead of blue)