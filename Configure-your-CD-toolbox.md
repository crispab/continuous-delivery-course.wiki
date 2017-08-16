In order to build the sample project in Jenkins, you need to do some initial configuration of your tools as well as your local development environment.

# Create a new repository in GitLab

1. Goto the GitLab start page, http://localhost:8050, and set the admin password `gitlab4u`
1. Register a new user named `developer` with password `developer`
1. Create a new, private, repository named `cd-course-sample`
1. Create SSH key pair (`ssh-keygen -t rsa -N """`) if not already existing and add the public SSH key your GitLab account 

# Push initial commit
Now, standing in your cloned copy of this project, copy the source code from the tag `1-initial-commit` to a separate location and push it to the GitLab repository `cd-course-sample`:
     
    git checkout tags/1-initial-commit
    mkdir ~/cd-course-sample/
    cp -r code/* ~/cd-course-sample/
    