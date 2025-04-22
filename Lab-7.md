## Overview
In this lab you will work on the previously installed and configured Jenkins instance. 
We will use environment credentials for masking sensitive data, such as user and password, then push new images with different tags in Docker Hub.
Finally we will fetch an image version from Docker Hub and deploy our application from a Jenkins pipeline.
Lastly as an extra mile we will perform a series of steps for deploying our application in a K8s cluster.

## Continuous Delivery

### 1. Adding a tag to the git repository
In order to provide continuous delivery of new software, we need to add the tag with the new release version that the Jenkins build creates for new code to the git repository. This way, we will ensure that next time a new version of the image will be created.
- [Do this only if it was not done in the last lab.] Add a new secret in Jenkins named `github_token`. It will be used to push to your git repository. See [here](https://techglimpse.com/git-push-github-token-based-passwordless/) instructions about how to create one.
- Add a new environment variable in Jenkinsfile your previously created file called `GITHUB_TOKEN` that reads from the previous created secret:
```groovy
 environment {
        DOCKER_PASSWORD = credentials("docker_password")
        GITHUB_TOKEN = credentials("github_token")
    }
```

OBS: you can use the following documentation https://www.jenkins.io/doc/book/pipeline/syntax/ for working with environment `credentials()` function to extract the `USERNAME` and `PASSWORD` and go to `Example 7. Username and Password Credentials` paragraph

- Change the existing `git tag` commands - add a `| sort --version-sort | tail -1`. This way the command will fetch only the latest tag. Also, change the definitions to environment variables. E.g.
```groovy
script {
   sh([script: 'git fetch --tag', returnStdout: true]).trim()
   env.MAJOR_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 1', returnStdout: true]).trim()
   env.MINOR_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 2', returnStdout: true]).trim()
   env.PATCH_VERSION = sh([script: 'git tag | sort --version-sort | tail -1 | cut -d . -f 3', returnStdout: true]).trim()
   env.IMAGE_TAG = "${env.MAJOR_VERSION}.\$((${env.MINOR_VERSION} + 1)).${env.PATCH_VERSION}"
}
```
- Add the following two commands in Jenkinsfile under the steps from the stage that pushes the artifact to docker hub:
```groovy
sh "git tag ${env.IMAGE_TAG}"
sh "git push https://$GITHUB_TOKEN@github.com/<YOUR_ORG>/service.git ${env.IMAGE_TAG}"
```

### CONFIG
- In `docker-compose.yml` go to `jenkins` service and add after `user: 0:0` the snippet:
```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```
This is needed for step 3 but because a container restart is needed it's better to do it here.
Then run again `./start.sh` - you'll see that `jenkins` container will be recreated with the new settings.

### 2. Run the application

First, we need to change `docker-compose.yml` to fetch the `hello-img` from docker hub.
- Add the artifact repository tag `<your_username>` to the `hello-img` and also the `${IMAGE_TAG}` version like this:
```yaml
image: alinaeftn/hello-img:${IMAGE_TAG}
```
- Remove the `build .` step for service `hello` from `docker-compose.yml`.
- Add a new stage in Jenkinsfile that executes `"IMAGE_TAG=${env.IMAGE_TAG} docker compose up -d hello mongo"`
- Before running the pipeline kill the currently running container for your application and for database. Do not use `./stop.sh` because that will also stop Jenkins. Also be careful not to kill Jenkins by yourself. 
```bash
docker ps           #get container id
docker kill <id>    #kill the container
```
After this you can run the Jenkins pipeline from inside your `Organization Folder` -> service -> `jenkins` -> Build. 

You should observe that the 2 containers (application and database) are recreated and you can access the hello-world endpoint (or other endpoints defined by yourself)

### 3. Run the integration tests
 
- Add a new stage in Jenkinsfile that executes `./gradlew testIT`.
- Because the containers start in Jenkins, `localhost` is not recognized and has to be replaced with `host.docker.internal` in all configs, at least in the following places:
  - `src/main/resources/application.properties`
  - IT test class

- Re-run the Jenkins pipeline

By this point you should have the following:
- Build & Test stage
- Another stage which creates new versions for `App` and pushes inside Docker Hub
- One container with `App` started locally which use latest image for `App` from Docker Hub for deployment
- One container for Database started locally
- Integration tests executed inside Jenkins pipeline

You can read more about `host.docker.internal` [here](https://docs.docker.com/desktop/networking/#i-want-to-connect-from-a-container-to-a-service-on-the-host).

### [BONUS] Use Kubernetes for deployment:

In a real world, the deployment doesn't stay on the same machine with the CI Server. The deployments are done on clusters in cloud, on virtual machines in cloud or on physical servers maintained by the system administrators.   
For this step, we will use minikube to create a local Kubernetes cluster since we do not have access to cloud infrastructure.

#### Prerequisites
1. Start a minikube cluster. Read more about Minikube [here](https://minikube.sigs.k8s.io/docs/start/).
```bash
minikube start
```
2. Check the kubernetes files from `infrastructure/kubernetes/` directory. Update the container config from hello.yaml as follows:
- Change `image: robertpoziumschi/hello-img-pipeline:v1.2.0` with your repository and image name and version. The version needs to be updated every time a commit is pushed to main.
Note: There are some templating scripts for this in order to avoid editing the manifests files each time, [Helm](https://helm.sh/) is one of them and the most popular in the Kubernetes world.

#### Steps:
0. Kill again the currently running container for your application and for database, if still running.
1. Deploy the database. The database is deployed once, when we start the project. It is a best practice to have scripts for deploying and initializing it, but those scripts will not stay in the CI/CD pipeline since we don't need to deploy it each time.
    ```bash
    kubectl apply -f mongo.yaml
    ```  
- Check the deployment is up and running:  
    ```bash
    kubectl get deployment mongo
    ```

2. Deploy the application:  
    ```bash
    kubectl apply -f hello.yaml
    ```

- Check the deployment is up and running:  
    ```bash
    kubectl get deployment hello
    ```

4. Create a tunnel between the minikube cluster and localhost by running:  
    ```bash
    minikube service hello --url
    ```  
    This is necessary in order to have access to your service from localhost. Get the returned url and use it to call your application:
    ```bash
    curl <url>/hello-world
    ```

6. Run `kubectl get services` and look at the differences between the two services you created (mongo and hello in our example).

#### Helpful kubectl commands:
- Check container logs:
    1. Extract the application pod name:  
        ```bash
        kubectl get pods
        ```  
    2. Extract logs:  
        ```bash
        kubectl logs <POD_NAME>
        ```

- Check deployments:
    ```bash
    kubectl get deployments
    ```
- Delete existing objects for both `hello` and `mongo`:  
    ```bash
    kubectl delete deploy <DEPLOYMENT_NAME>
    ```  
    ```bash
    kubectl delete service <SERVICE_NAME>
    ```
- Stop minikube
   ```bash
   minikube stop
   ```


### Helpful links
- [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
- [Adding a secret](https://www.jenkins.io/doc/book/using/using-credentials/#adding-new-global-credentials) to Jenkins
- [Kubernetes getting started](https://kubernetes.io/docs/setup/)
