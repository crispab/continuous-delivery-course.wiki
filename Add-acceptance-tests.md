In order to keep the confidence and high code quality, we need fast feedback that tells us whenever we break existing functionality or business rules. A good way to achieve faster feedback is to write test code concurrently with the production code and let Jenkins execute the tests as a part of the build. 

One particular type of tests is really valuable, so-called acceptance tests. These tests are typically written in a business-friendly format and helps the PO, testers, and developers to agree upon the acceptance criteria for when a story is considered to be done. Also, the acceptance criteria tends to live longer than the system itself.

In this course, we are going to use Cucumber as the tool for implementing acceptance criteria. So, in the `pom.xml`, add the following dependencies:

```xml
<dependency>
  <groupId>info.cukes</groupId>
  <artifactId>cucumber-java</artifactId>
  <version>1.2.5</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>info.cukes</groupId>
  <artifactId>cucumber-junit</artifactId>
  <version>1.2.5</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>info.cukes</groupId>
  <artifactId>cucumber-spring</artifactId>
  <version>1.2.5</version>
  <scope>test</scope>
</dependency>
``` 
