In a typical continuous delivery setup, you build a release candidate for each change (commit). The candidate is then tested in various environments and may even reach the production environment. In our setup we use Nexus for storing the release candidates. Instead of implement the release procedure, using the release plugin, we just branch, update the version, build it, and then deploy the artifact to Nexus. So, in Jenkins:
1. Create a string parameter in `1-build`, called `MAJOR_VERSION`, with default value of `1.0`
2. Replace the "Invoke top-level Maven targets" action with an "Execute shell" action with the following content
```
git checkout -b ${MAJOR_VERSION}.${BUILD_NUMBER} 
mvn versions:set -DnewVersion=${MAJOR_VERSION}.${BUILD_NUMBER}
mvn clean deploy -DskipTests
git commit -a -m "${MAJOR_VERSION}.${BUILD_NUMBER}"
git push -u origin ${MAJOR_VERSION}.${BUILD_NUMBER}
```