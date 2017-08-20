In order to build the sample project in Jenkins, you need to do some initial configuration of your tools as well as your local development environment.

# Integrate local build with GitLab

## Create a new repository in GitLab

1. Goto the GitLab start page, http://localhost:8050, and set the admin password `gitlab4u`
1. Register a new user named `developer` with password `developer`
1. Create a new, private, repository named `cd-course-sample`
1. Create an SSH key pair on your host (`ssh-keygen -t rsa -N """`) and add the public SSH key your GitLab account 

## Push initial commit to GitLab
Now, standing in your cloned copy of this project, copy the source code from the tag `1-initial-commit` to a separate location and push it to the GitLab repository `cd-course-sample`:

```     
git checkout tags/1-initial-commit
mkdir ~/cd-course-sample/
cp -r code/* ~/cd-course-sample/
cd ~/cd-course-sample/
mvn clean
git init
git remote add origin ssh://git@127.0.0.1:522/developer/cd-course-sample.git
git add .
git commit -m "Initial commit"
git push -u origin master
```
# Integrate Jenkins with GitLab


# Configure Nexus
1. Goto http://localhost:8081, login using `admin` and `admin123`
1. Create a new repository, using recipe `maven2(group)` and name `maven-group`
1. Add the repositories `maven-central`, `maven-snapshots`, and `maven-releases`

# Integrate local build with Nexus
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
Verify that the same mirror settings is applied in your Jenkins box as well, in addition
to having credentials for pushing to the repositories:

```
docker exec -it jenkins bash
cat /etc/maven/settings.xml
exit
```

