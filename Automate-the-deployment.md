Deploying an application to a test environment, or any any environment for that matter, is sometimes a manual, frightening, and not so frequent task. In this section, we will remove some of this burden by automate the deployment process. When done, you will have a deployment process in Jenkins that automatically deploys every new release candidate created.

# Introducing Ansible

[Ansible](https://www.ansible.com/) is a tool that helps you to configure our infrastructure, deploy our application, and automate tasks in general. The configuration is specified in playbooks, which is ordinary text files. Thus, we can keep these files together with our other source code. Thus, Ansible helps us to fulfill a desirable best practice, to also consider infrastructure as code.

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
1. Create a new freestyle project, `2-deploy-to-test`, with the following settings:
* String parameter: `RELEASE_VERSION`
* Source Code Management: 
  * Git repo: `ssh://git@gitlab:22/developer/cd-course-sample.git`
* Build step: "Execute shell": 
```
cd ${WORKSPACE}/inventories/test
ansible-playbook web.yml -i hosts --extra-vars \
    "version=${RELEASE_VERSION} ansible_ssh_pass=root"
```
2. Save, and click "Build with parameters", setting the RELEASE_VERSION to the latest release (see http://localhost:8081/#browse/search=keyword%3Dcd-course-sample)

3. When completed, verify that the deploy by visiting http://localhost:18090/customers/1

## Add the deployment job to the build pipeline

* Parameterized Trigger plugin
* description setter plugin

## Add a smoke test

* curl + grep

## Conclusion

