## Continuous Delivery

### 1. Adding a tag to the git repository
In order to provide continuous delivery of new software, we need to add the tag with the new release version that the Jenkins build creates for new code to the git repository. This way, we will ensure that next time a new version of the image will be created.
- Add a new secret in Jenkins named `github_token`. It will be used to push to your git repository. See [here](https://techglimpse.com/git-push-github-token-based-passwordless/) instructions about how to create one.
- Add a new environment variable in Jenkinsfile called `GITHUB_TOKEN` that reads from the previous created secret:
```bash
 environment {
        DOCKER_PASSWORD = credentials("docker_password")
        GITHUB_TOKEN = credentials("github_token")
    }
```
- Change the existing commands tag use `git tag` and add a `| sort --version-sort | tail -1`. This way the command will fetch only the latest tag. Also, change the definitions to environment variables. E.g.
```bash
script {
   sh([script: 'git fetch --tag', returnStdout: true]).trim()
   env.MAJOR_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 1', returnStdout: true]).trim()
   env.MINOR_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 2', returnStdout: true]).trim()
   env.PATCH_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 3', returnStdout: true]).trim()
   env.IMAGE_TAG = "${env.MAJOR_VERSION}.\$((${env.MINOR_VERSION} + 1)).${env.PATCH_VERSION}"
}
```
- Add the following two commands in Jenkinsfile under the steps from the stage that pushes the artifact to docker hub:
```bash
sh "git tag ${env.IMAGE_TAG}"
sh "git push https://$GITHUB_TOKEN@github.com/alinaeftn/service.git ${env.IMAGE_TAG}"
```

### 2. Run the application
First, we need to change `docker-compose.yml` to fetch the `hello-img` from docker hub.
- Add the artifact repository tag `<your_username>` to the `hello-img` and also the `${IMAGE_TAG}` version like this
```yaml
image: alinaeftn/hello-img:${IMAGE_TAG}
```
- Remove the `build .` step from `docker-compose.yml`
- Add a new stage in Jenkinsfile that executes `"IMAGE_TAG=${env.IMAGE_TAG} docker-compose up -d hello`


### 3. Run the integration tests


### Helpful links
- [Adding a secret](https://www.jenkins.io/doc/book/using/using-credentials/#adding-new-global-credentials) to Jenkins
