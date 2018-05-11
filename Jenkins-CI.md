1. **Configure System** 

    - **Jenkins Location** - *Specify System Admin e-mail address*
    - **GitHub** - *Set your GitHub Servers*
    - **Extended E-mail Notification** - *Configure your smtp server*

1. **Global Tool Configuration** to set up maven, JDK, git and so on.

1. Set up a **Multibranch Pipeline** item in your Jenkins.

    - **Branch Sources**
    - **Build Configuration**

1. Review **Jenkinsfile** file in root folder.

1. Add **Webhook(http://yourserver/jenkins/github-webhook/)** to your GitHub repo.

Note: Just master branch can be deployed to your specified destination path, others will be built after you push code.