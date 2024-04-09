## Continuous Delivery

### 1. Adding a tag to the git repository
In order to provide continuous delivery of new software, we need to add the tag with the new release version that the Jenkins build creates for new code to the git repository. This way, we will ensure that next time a new version of the image will be created.
- [Do this only if it was not done in the last lab.] Add a new secret in Jenkins named `github_token`. It will be used to push to your git repository. See [here](https://techglimpse.com/git-push-github-token-based-passwordless/) instructions about how to create one.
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
sh "git push https://$GITHUB_TOKEN@github.com/<username>/service.git ${env.IMAGE_TAG}"
```

### 2. Run the application
For this part we'll need docker compose in Jenkins. In `docker-compose.yml` go to `jenkins` service -> volumes and add 
```yaml
- /usr/libexec/docker/cli-plugins/docker-compose:/usr/libexec/docker/cli-plugins/docker-compose
```
This will allow Jenkins to use the docker compose from CodeSpace. 
- In `docker-compose.yml` go to `jenkins` service and add after `user: 0:0` the snippet:
```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```
This is needed for step 3 but added here in order to restart the container only once.
Then run again `./start.sh` - you'll see that jenkins container will be recreated with the new settings.

First, we need to change `docker-compose.yml` to fetch the `hello-img` from docker hub.
- Add the artifact repository tag `<your_username>` to the `hello-img` and also the `${IMAGE_TAG}` version like this
```yaml
image: alinaeftn/hello-img:${IMAGE_TAG}
```
- Remove the `build .` step from `docker-compose.yml`. Change `MONGODB_CONECTION_URL` to `mongodb://root:example@mongo:27017/` so the service can access now the database based on its name.
- Add a new stage in Jenkinsfile that executes `"IMAGE_TAG=${env.IMAGE_TAG} docker compose up -d hello mongo"`
- Before running the pipeline kill the currently running container for your application and for database.
```bash
docker ps           #get container id
docker kill <id>    #kill the container
```
After this you can run the pipeline.

### 3. Run the integration tests
- Add a new stage in Jenkinsfile that executes `./gradlew testE2E`.
- Because the containers start in Jenkins there `localhost` has to be replaced with `host.docker.internal` in all configs, at least in: 
1. src/main/resources/application.properties
2. end to end test class

You can read more about `host.docker.internal` [here](https://docs.docker.com/desktop/networking/#i-want-to-connect-from-a-container-to-a-service-on-the-host).

### [BONUS] Use Kubernetes for deployment:

In a real world, the deployment doesn't stay on the same machine with the CI Server. The deployments are done on clusters in cloud, on virtual machines in cloud or on physical servers maintained by the system administrators.   
For this step, we will use minikube to create a local Kubernetes cluster since we do not have access to cloud infrastructure.

#### Prerequisites:
1. Install kubectl:
[https://kubernetes.io/docs/tasks/tools/#kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
2. Install minikube and start a cluster:
[https://minikube.sigs.k8s.io/docs/start/](https://minikube.sigs.k8s.io/docs/start/)
3. Add the kubernetes files from [here](https://github.com/UNIBUC-PROD-ENGINEERING/service/tree/main/infrastructure/kubernetes) to your repository. Update the container config from hello.yaml as follows:
- Change `image: robertpoziumschi/hello-img-pipeline:v1.2.0` with your repository and image name and version. The version needs to be updated every time a commit is pushed to main.
Note: There are some templating scripts for this in order to avoid editing the manifests files each time, [Helm](https://helm.sh/) is one of them and the most popular in Kubernetes world.

#### Steps:
1. Deploy the database. The database is deployed once, when we start the project. It is a best practice to have scripts for deploying and initializing it, but those scripts will not stay in the CI/CD pipeline since we don't need to deploy it each time.
    ```bash
    kubectl apply -f mongo.yaml
    ```  
- Check the deployment is up and running:  
    ```bash
    kubectl get deployment mongo
    ```

2. Change the deployment stage in your Jenkinsfile to use the Kubernetes config file instead of Docker Compose.  
    ```bash
    sh 'kubectl apply -f kubernetes/hello.yaml'
    ```

3. Push changes to repository.

4. Create a tunnel between the minikube cluster and localhost by running:  
    ```bash
    minikube tunnel
    ```  
    This is necessary in order to have access to your service from localhost.

5. Run your Jenkins job and check that the application has been successfully deployed.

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
- Delete existing objects:  
    ```bash
    kubectl delete deploy <DEPLOYMENT_NAME>
    ```  
    ```bash
    kubectl delete service <SERVICE_NAME>
    ```


### Helpful links
- [Adding a secret](https://www.jenkins.io/doc/book/using/using-credentials/#adding-new-global-credentials) to Jenkins
- [Kubernetes getting started](https://kubernetes.io/docs/setup/)
