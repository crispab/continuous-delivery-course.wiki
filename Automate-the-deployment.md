Deploying an application to a test environment, or any any environment for that matter, is sometimes a manual, frightening, and not so frequent task. In this section, we will remove some of this burden by automate the deployment process. When done, you will have a deployment process in Jenkins that automatically deploys every new release candidate created.

# Introducing Ansible

[Ansible](https://www.ansible.com/) is a tool that will help us to automate the provisioning of run environment as well as the application itself. Ansible is based on text files and a command-line tool. Thus, we can keep these files together with our other source code. Thus, Ansible helps us to fulfill a desirable best practice, to also consider infrastructure as code.

## Add Ansible to Jenkins and add a start our test environment

```
cd continuous-delivery-course/tools
docker-compose stop jenkins
git co <deploy-tag>
docker-compose build jenkins test
docker-compose up -d jenkins test
``` 

## Add the Ansible playbook to our code base 

```
cd continuous-delivery-course
cp -r code/inventories ~/cd-course-sample/
cd ~/cd-course-sample
git add inventories
git commit -m "Add ansible playbook for test"
git push origin master
```

## Create a deployment job
In Jenkins:
1. Goto http://localhost:8080/ and create a new freestyle job called "2-deploy-to-test".


1. You may now, optionally, install the "Green Balls" plugin as well, since green balls are better than blue ones :-)
1. Goto job 1-build and, under Build Triggers:
  * Select "Build when change is pushed to GitLab"
  * In "Advanced..."
    * In "Filter branches by name", only allow the branch `master` to trigger a build
    * Generate a secret token, copy the token, then click on "Save"
    

## Automate the deployment job

## Conclusion

