In order to build the sample project in Jenkins, you need to do some initial configuration of your tools as well as your local development environment.

# Configure GitLab

## Create a new repository in GitLab

1. Goto the GitLab start page, http://localhost:8050, and set the admin password `developer`
1. Register a new user named `developer` with password `developer`
1. Create a new, private, project named `cd-course-sample`
1. Create an SSH key pair on your host (`ssh-keygen -t rsa -N """`) and add the public SSH key to your GitLab account 

## Push initial commit to GitLab
Now, standing in your cloned copy of this project, `continuous-delivery-course`, copy the source code from the tag `1-local-build` to a separate location and push it to the GitLab repository `cd-course-sample`:

```     
git checkout tags/1-local-build
mkdir ~/cd-course-sample/
rm -rf ~/cd-course-sample/*
cp -r code/* ~/cd-course-sample/
cd ~/cd-course-sample/
mvn clean
git init
git remote add origin ssh://git@127.0.0.1:522/developer/cd-course-sample.git
git add .
git commit -m "Initial commit"
git push -u origin master
```
(When issuing the last command, you will be asked to add the `127.0.0.1:522` to your list of known hosts. Answer "yes") 

To verify, goto http://localhost:8050/developer/cd-course-sample and check that the files indeed was added.

# Configure Jenkins
1. Goto Jenkins (http://localhost:8080) and set initial admin password (found in your host at `tools/jenkins-data/secrets/initialAdminPassword`)
1. Select "Install suggested plugins" (then wait for a few minutes for the plugins to be installed)
1. Create a user, `developer`, password `developer`

# Integrate Jenkins with GitLab
Add the GitLab host as a "known host" to Jenkins and then generate an SSH key pair in 
Jenkins. Finally, add the public SSH key to your developer account in GitLab:

```
docker exec -it jenkins bash
ssh-keygen -t rsa -N "" -f /var/jenkins_home/.ssh/id_rsa
ssh-keyscan -t rsa gitlab > ~/.ssh/known_hosts
cat ~/.ssh/id_rsa.pub
```
Finally, copy the contents of id_rsa.pub and add it as an SSH key to your GitLab account.


# Configure Nexus
1. Goto http://localhost:8081, login using `admin` and `admin123`
1. Create a new repository, using recipe `maven2(group)` and name `maven-group`
1. Add the repositories `maven-central`, `maven-snapshots`, and `maven-releases`

# Integrate local environment with Nexus
1. Update your local settings.xml (`~/.m2/repository/settings.xml`) with the new mirror:

```xml
<mirrors>
  <mirror>
    <id>central</id>
    <name>central</name>
    <url>http://localhost:8081/repository/maven-group/</url>
    <mirrorOf>*</mirrorOf>
  </mirror>
</mirrors>
```

2. Test to build locally with Nexus as the mirror
```
rm -rf ~/.m2/repository/org/springframework
mvn clean install
```
# Integrate Jenkins with Nexus

1. Add user `jenkins` and email `jenkins@domain.com` to the Global Git configuration under "Managed Jenkins/Configure System/Git plugin"
1. Verify that the same mirror settings is applied in your Jenkins box as well, in addition
to having credentials for pushing to the repositories:

```
docker exec -it jenkins bash
cat /etc/maven/settings.xml
exit
```

1. In the pom.xml, add the distribution management information:

```xml
<distributionManagement>
  <snapshotRepository>
    <id>nexus-snapshots</id>
    <url>http://nexus:8081/repository/maven-snapshots/</url>
  </snapshotRepository>
  <repository>
    <id>nexus-releases</id>
    <url>http://nexus:8081/repository/maven-releases/</url>
  </repository>
</distributionManagement>
```

1. Push the changes to GitLab:
git add pom.xml
git commit -m "Add distribution management information"
git push origin






1. Push the changes to GitLab:

```
git add pom.xml
git commit -m "Add distribution management information"
git push origin
```


