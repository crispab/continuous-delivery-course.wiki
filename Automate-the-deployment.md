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

## Automate the deployment job

## Conclusion

