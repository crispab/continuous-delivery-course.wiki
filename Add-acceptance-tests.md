In order to keep the confidence and high code quality, we need fast feedback that tells us whenever we break existing functionality or business rules. A good way to achieve faster feedback is to write test code concurrently with the production code and let Jenkins execute the tests as a part of the build. 

One particular type of tests is really valuable, so-called acceptance tests. These tests are typically written in a business-friendly format and helps the PO, testers, and developers to agree upon the acceptance criteria for when a story is considered to be done. Also, the acceptance criteria tends to live longer than the system itself.

In this course, we are going to use Cucumber as the tool for implementing acceptance criteria:
1. On your local machine, checkout the git tag named `3-add-acceptance-tests`.
2. Copy the contents in code
