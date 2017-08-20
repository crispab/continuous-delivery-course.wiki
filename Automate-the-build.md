# Create your first Jenkins job
1. Create a freestyle job, `1-build`, with the following settings:
* Source Code Management: 
  * Git repo: `ssh://git@gitlab:22/developer/cd-course-sample.git`
  * Repository browser: select gitlab and URL as `http://localhost:8050/developer/cd-course-sample`
* Build: add "Invoke top-level maven targets": `mvn clean install -U`
* Post-build Actions: Add "Publish JUnit test report" where Test report XMLs is `target/surefire-reports/*.xml`
1. Save, and click "Build Now". You should now enjoy a successful build and a generated test report.

