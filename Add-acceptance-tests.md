In order to keep the confidence and high code quality, we need fast feedback that tells us whenever we break existing functionality or business rules. A good way to achieve faster feedback is to write test code concurrently with the production code and let Jenkins execute the tests as a part of the build. 

One particular type of tests is really valuable, so-called acceptance tests. These tests are typically written in a business-friendly format and helps the PO, testers, and developers to agree upon the acceptance criteria for when a story is considered to be done. Also, the acceptance criteria tends to live longer than the system itself.

# Implement acceptance test, using Cucumber
In this course, we are going to use Cucumber as the tool for implementing acceptance criteria. So, checkout the tag named `3-add-acceptance-tests`, replace the sample project contents, and finally push to GitLab:

```
cd continuous-delivery-course/
git checkout tags/3-add-acceptance-tests
rm -rf ~/cd-course-sample/src/*
cp -r code/* ~/cd-course-sample/
cd ~/cd-course-sample/
mvn clean
git add pom.xml src
git commit -m "Add acceptance tests"
git push origin master
``` 

# Add test report and living documentation

In order to view the tests and the result in Jenkins:

1. Install the Jenkins plugins "Cucumber reports" and "Cucumber Living Documentation Plugin":
1. Goto the job `1-build` and add "Cucumber reports" and "Living documentation" in the "Post-build Action" section 
1. Now, trigger another build, and you should see both the test report and documentation