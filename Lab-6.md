## Overview
In this lab you will work on installing Jenkins on our local machines and running a job that will build a new image every time. The job will also be configured for pushing the image to a public repository.

## CI with Jenkins

### Install Jenkins
- [Install Jenkins](https://www.jenkins.io/doc/pipeline/tour/getting-started/) by following the steps from the link provided
- Start Jenkins on port 8083
- Login to Jenkins and go to `Dashboard` -> `Manage Jenkins` -> `Manage Plugins` and search for `GitHub plugin`. Install it and restart Jenkins. (If it is already installed, skip this step).
- Go to `Dashboard`. Select `New item` and add a new folder.

#### 1. Add a job that will build the image
- In the new folder hit `New item` again and add a `Freestyle project`.
- Go to Git -> Repositories -> Repository URL and add the git URL for your hello service.
- Configure the new job to build git `main` branch.
- Configure the new job to invoke gradle. Build -> Invoke Gradle script -> add `clean build` under Tasks.
- Run the job.   
    *  If the job fails with gradle error `error=2 No such file or directory`, it means the VM doesn't have gradle installed. Run `sudo snap install gradle` and make sure gradle version is >= 7.2 - `gradle -version`.   
    *  If the job fails with docker cannot being accessed from Jenkins, the docker socket permissions need to be changed on the VM. Run `chmod 666 /var/run/docker.sock`.

#### 2. Adding image build with a different version
- Go to job and hit `Configure`
- Add the section below under `Build -> Execute Shell`
```bash
export MAJOR_VERSION=`git tag | cut -d . -f 1`
export MINOR_VERSION=`git tag | cut -d . -f 2`
export PATCH_VERSION=`git tag | cut -d . -f 3`
## Increment minor version in order to create a new one
export NEW_MINOR_VERSION="$((MINOR_VERSION + 1))"
export IMAGE_VERSION=$MAJOR_VERSION.$NEW_MINOR_VERSION.$PATCH_VERSION
## Build a new image with the new version tag
docker build -t hello-img:$IMAGE_VERSION .
```

#### 3. Publishing image to public docker hub
- Got to [docker hub](https://hub.docker.com) and create a free account
- Change the last docker command from 
```bash
docker build -t hello-img:$IMAGE_VERSION .
```
to
```bash
docker build -t <username>/hello-img:$IMAGE_VERSION .
```
- Add the following two lines at the end of the shell script
```bash
# Having the password in clear here is not a good practice. It should be added as a secret in Jenkins and fetched from it.
docker login docker.io -u <username> -p <password>
## Publish the new image to a public repository
docker push <username>/hello-img:$IMAGE_VERSION
```

#### 4. Use a Jenkinsfile to do the steps above
- Fetch the upstream latest main. You will have a `Jenkinsfile` on the root code.
- Add an [Organization Scan](https://www.jenkins.io/doc/book/pipeline-as-code/#organization-folders) for your github organization
- Add the organization name under Projects -> Github Organization -> owner and save the config
- Scan organization and check the new automated job created and its status. If the Organization Scan Logs show multiple repositories being scanned, use the `Include` regex on organization configuration to use only the `service` repo. E.g. `.*service`
- Similar, if you have multiple branches on your repository, you can use a regex on the `branches` field.
- Add a new stage in Jenkinsfile to publish the artifact to doker hub. E.g. for tagging the image:
```
stage('Tag image') {
      steps {
        script {
            GIT_TAG = sh([script: 'git fetch --tag && git tag', returnStdout: true]).trim()
            MAJOR_VERSION = sh([script: 'git tag | cut -d . -f 1', returnStdout: true]).trim()
            MINOR_VERSION = sh([script: 'git tag | cut -d . -f 2', returnStdout: true]).trim()
            PATCH_VERSION = sh([script: 'git tag | cut -d . -f 3', returnStdout: true]).trim()
        }
        sh "docker build -t alinaeftn/hello-img:${MAJOR_VERSION}.\$((${MINOR_VERSION} + 1)).${PATCH_VERSION} ."
      }
}
```
- Check [Docker Hub](https://hub.docker.com/repositories) to see if the image was pushed.

### Helpful links
- Add webhooks on github repo for triggering [automated builds](https://devopscube.com/jenkins-build-trigger-github-pull-request/) at PR time
- Using a [Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/) will also help fetching secrets from Jenkins credentials.
- [Adding a secret](https://www.jenkins.io/doc/book/using/using-credentials/#adding-new-global-credentials) to Jenkins
