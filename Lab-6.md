## Overview
In this lab you will work on installing Jenkins on our local machines and running a job that will build a new image every time. The job will also be configured for pushing the image to a public repository.
For this lab create a new branch named `jenkins` and push it to remote. All changes should be done to this branch.

## CI with Jenkins

### Install Jenkins
A brand new Jenkins install has already been provided for you in the `docker-compose.yml` file. The Jenkins container can be started using `./start.sh` or `bash start.sh` command.
>IMPORTANT: Keep in mind that in order to run the `start.sh`, you need to have a local Docker image for `hello` service, which can be done by running `make build`.

<!-- - [Install Jenkins](https://www.jenkins.io/doc/pipeline/tour/getting-started/) by following the steps from the link provided
- Start Jenkins on port 8083
- Login to Jenkins and go to `Dashboard` -> `Manage Jenkins` -> `Manage Plugins` and search for `GitHub plugin`. Install it and restart Jenkins. (If it is already installed, skip this step).
- Go to `Dashboard`. Select `New item` and add a new folder. -->

#### First time setup of Jenkins
After starting the Jenkins container, there is a first time setup required in order to activate the Jenkins server.
- Inside Codespaces under the `PORTS` tab, access the Jenkins UI page mapped to port `8082`
- Open in browser and wait for an admin password prompt to show up on the web page
- Copy the Jenkins admin password by running in the Codespaces terminal:
```bash
docker exec service-jenkins-1 cat /var/jenkins_home/secrets/initialAdminPassword
```
- Select `Install suggested plugins`. This list of suggested plugins includes all necessary plugins for further advancing in this lab
- Wait for all the plugins to finish installing on the Jenkins container
- Skip the `Create First Admin User` prompt by pressing `Skip and continue as admin`. If `SKIP` option is selected, you can reuse the admin password provided in the `/var/jenkins_home/secrets/initialAdminPassword` file.
- Leave the `Instance Configuration` -> `Jenkins URL` as it is and select `Save and Finish` -> `Start using Jenkins`

Congratulations! Now you have your own Jenkins server.

#### 0. Gradle & JDK setup
There are two more step required in order to advance this lab: First, install Gradle on the Jenkins container.
- Go to `Manage Jenkins`(top right wheel or add `/manage` to URI) -> `Tools` -> `Add Gradle`
- Select version `Gradle 8.13` (last stable). Give a suggesting name for the install, such as `gradle-8`.

> IMPORTANT: Leave the `Install automatically` button checked. Jenkins will later install Gradle when you first run your Jenkins job.
- Select `Save` at the button of the page

Now, install JDK21:
- Go to `Manage Jenkins`(top right wheel or add `/manage` to URI) -> `Tools` -> `JDK installations` -> `Add JDK`
- Give a suggesting name for the install, such as `jdk21`.
- Check `Install automatically` -> `Add installer` -> `Extract *.zip/.*tar.gz`.
- For download URL use `https://cdn.azul.com/zulu/bin/zulu21.40.17-ca-jdk21.0.6-linux_x64.tar.gz`.
- And `Subdirectory of extracted archive` is `zulu21.40.17-ca-jdk21.0.6-linux_x64`

- Select `Save` at the button of the page

#### 1. Add a job that will build the image
- Go to `Dashboard`(or click on `Jenkins` top left icon). Select `New item` and select `Folder` and give it a name `Ok`. Save the default folder settings.
- Inside created folder hit `New item` again and select `Freestyle project`, give it a name and press `Ok`.
- Inside `Freestyle Project` -> Go to `Source Code Management` -> Select `Git` -> `Repositories` -> `Repository URL` and add the git URL for your hello service.
- Configure the new job to build git `jenkins` branch -> `Branches to build` -> replace `*/master` with `jenkins`
- Configure the new job to invoke gradle -> Go to `Build Steps` -> Add build step -> Invoke Gradle script -> Invoke Gradle -> choose the Gradle version you've setup in the previous step -> Tasks and add `clean build`
- Save the configuration
- Run the job by pressing `Build Now`
- The build should run for a few minutes (it was also installing Gradle in the background) and finish with `Success`.

#### 2. Adding image build with a different version
In order to create a new image with updated code, we will be using `git tag` to mark which version corresponds to which state of the code.
First, let's create a new tag with the current code.
- Open a new Codespaces terminal
- Create a new git tag: `git tag 1.0.0`
- Push this newly created tag to upstream: `git push --tags`

Now, you should see the `1.0.0` under `Tags` in your main repository.

Now, let's configure Jenkins to tag the `hello` service Docker image with the correct Docker tag.

- Go to job configured at step 1 and hit `Configure`
- Add the section below under `Build Steps -> Add build step -> Execute Shell`
```bash
export MAJOR_VERSION=`git tag | cut -d . -f 1`
export MINOR_VERSION=`git tag | cut -d . -f 2`
export PATCH_VERSION=`git tag | cut -d . -f 3`
## Increment minor version in order to create a new one
export NEW_MINOR_VERSION=$((MINOR_VERSION + 1))
export IMAGE_VERSION=$MAJOR_VERSION.$NEW_MINOR_VERSION.$PATCH_VERSION
## Build a new image with the new version tag
docker build -t hello-img:$IMAGE_VERSION -f /Dockerfile .
```
- Run the Jenkins job again. It should finish with `Success`.

#### 3. Publishing image to public docker hub
- Got to [docker hub](https://hub.docker.com) and create a free account
- Change the last docker command from 
```bash
docker build -t hello-img:$IMAGE_VERSION -f /Dockerfile .
```
to
```bash
docker build -t <username>/hello-img:$IMAGE_VERSION -f /Dockerfile .
```
- Add the following two lines at the end of the shell script
```bash
# Having the password in clear here is not a good practice. It should be added as a secret in Jenkins and fetched from it.
docker login docker.io -u <username> -p <password>
## Publish the new image to a public repository
docker push <username>/hello-img:$IMAGE_VERSION
```
- Run the Jenkins job again. It should finish with `Success`.
- Check [Docker Hub](https://hub.docker.com/repositories) to see if the image was pushed.

#### 4. Use a Jenkinsfile to do the steps above
- Add new Jenkins Global credentials for Docker hub, with id `docker_password`
- You will find a `Jenkinsfile` in the `infrastructure` folder. We must update the script to make the `Jenkinsfile` aware of our JDK installation: under row `agent any` add the following snippet:
```bash
    tools {
        jdk 'jdk21' // This name must match the JDK installation name used in Jenkins Global Tool Configuration
    }
```
Don't forget to push the changes.

Configure `Organization Folder`
- Inside Jenkins `New item` and add an [Organization Folder](https://www.jenkins.io/doc/book/pipeline-as-code/#organization-folders) for your Github Organization
- Inside `Organization Folder` under `Projects` -> select `Github Organization` -> add `owner`. 
- Inside `Project Recognizers` -> `Script Path` use `infrastructure/Jenkinsfile` and save the config.

Scan `Organization Folder`
- Scan organization and check the new automated job created and its status.
   * Because you did not specified any user(anonymous access) you might see that the request quota towards Github is not enough(e.g. _Current quota for Github API usage has 41 remaining (1 over budget). Next quota of 60 in 41 min_).
   * In order to fix this create new secret credentials in Jenkins named `github_token`. See [here](https://techglimpse.com/git-push-github-token-based-passwordless/) instructions about how to create one. Use the credentials in the just created Github Organization.
- If the Organization Scan Logs show multiple repositories being scanned, use the `Include` regex on organization configuration to use only the `service` repo. E.g. `.*service`.
- Under `Behaviours add Filter by name (with regular expression)` found in section inside the repository(to get only a specific branch). Use `jenkins` as value.

Build and push images
- Add a new stage in Jenkinsfile to publish the artifact to Dockerhub. E.g. for tagging the image:
```groovy
stage('Tag image') {
      steps {
        script {
            GIT_TAG = sh([script: 'git fetch --tag && git tag', returnStdout: true]).trim()
            MAJOR_VERSION = sh([script: 'git tag | cut -d . -f 1', returnStdout: true]).trim()
            MINOR_VERSION = sh([script: 'git tag | cut -d . -f 2', returnStdout: true]).trim()
            PATCH_VERSION = sh([script: 'git tag | cut -d . -f 3', returnStdout: true]).trim()
        }
        sh "docker build -t <username>/hello-img:${MAJOR_VERSION}.\$((${MINOR_VERSION} + 1)).${PATCH_VERSION} ."
      }
}
```
- Check [Docker Hub](https://hub.docker.com/repositories) to see if the image was pushed.

### Helpful links
- Add webhooks on github repo for triggering [automated builds](https://devopscube.com/jenkins-build-trigger-github-pull-request/) at PR time
- Using a [Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/) will also help fetching secrets from Jenkins credentials.
- [Adding a secret](https://www.jenkins.io/doc/book/using/using-credentials/#adding-new-global-credentials) to Jenkins
