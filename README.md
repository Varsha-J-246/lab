# lab
Experiment 5: Container Orchestration and Scaling with Kubernetes
Procedure
Step 1: Open Docker Desktop








cmakkaya.medium.com


1. Open Docker Desktop.
2. Sign in to Docker Hub.
3. Wait until Docker Engine shows as running.
4. Go to Settings → Kubernetes.
5. Enable Kubernetes if it is not already enabled.
6. Wait until Kubernetes shows as running.
Checkpoint 1
 Both Docker Engine and Kubernetes should be running.
Step 2: Create the project folder
1. Go to your Desktop.
2. Create a new folder named kuber.
3. Right-click the folder.
4. Select Open with Code.
Your folder structure should look like this:
kuber

deployment.yaml

service.yaml



Step 3: Create deployment.yaml
In VS Code:
1. Click New File.
2. Name it deployment.yaml.
3. Copy and paste this code.

apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web-app

  template:
    metadata:
      labels:
        app: web-app

    spec:
      containers:
        - name: web-container
          image: traefik/whoami:latest
          ports:
            - containerPort: 80



Understanding this code:
- kind: Deployment – Creates a Deployment.
- name: web-app – Name of the Deployment.
- replicas: 3 – Creates three Pods.
- image – Specifies the container image.
- containerPort: 80 – Application listens on port 80.
Save the file using Ctrl + S.
Step 4: Create service.yaml
1. Click New File.
2. Name it service.yaml.
3. Paste this code.

apiVersion: v1
kind: Service

metadata:
  name: web-app-service

spec:
  type: ClusterIP

  selector:
    app: web-app

  ports:
    - port: 80
      targetPort: 80
      protocol: TCP



Understanding this code:
- kind: Service – Creates a Service.
- name: web-app-service – Name of the Service.
- type: ClusterIP – Provides an internal cluster network endpoint.
- selector – Selects Pods having the label app: web-app.
- port: 80 – Service port.
- targetPort: 80 – Container port.
Save using Ctrl + S.
Step 5: Open Command Prompt in the kuber folder
1. Go to your Desktop.
2. Open the kuber folder.
3. Right-click inside the folder.
4. Select Open in Terminal.
Alternatively, in VS Code select Terminal → New Terminal.

Check whether Kubernetes is connected:
kubectl get nodes


Expected output:
NAME             STATUS   ROLES
docker-desktop   Ready    control-plane


Checkpoint 2
 If you see Ready, Kubernetes is working.

If kubectl is not recognized, check that Docker Desktop is running and that its Kubernetes context is selected:
kubectl config current-context


It should normally show:
docker-desktop


Step 6: Deploy the application
Run these commands one by one:

Command 1: Apply Deployment
kubectl apply -f deployment.yaml


Expected output:
deployment.apps/web-app created


Command 2: Apply Service
kubectl apply -f service.yaml


Expected output:
service/web-app-service created


What happened?
- Kubernetes created the Deployment.
- Deployment instructed Kubernetes to create three Pods.
- Service created a stable network endpoint for those Pods.
Step 7: Verify the Pods
Run:
kubectl get pods


Expected output will look similar to:
NAME                       READY   STATUS
web-app-xxxxxxxxxx-xxxxx   1/1     Running
web-app-xxxxxxxxxx-xxxxx   1/1     Running
web-app-xxxxxxxxxx-xxxxx   1/1     Running


Your actual Pod names will be different.

Now run:
kubectl get deployments


You should see:
NAME      READY   UP-TO-DATE   AVAILABLE
web-app   3/3     3            3


Check Services:
kubectl get services


You should see web-app-service with port 80.

Check detailed Pod information:
kubectl get pods -o wide


This displays Pod IP addresses and the nodes on which they are running.
Step 8: Demonstrate load balancing
This is an important step because your lecturer can see the application responding through the Kubernetes Service.

First, create a test client:
kubectl run test-client --image=curlimages/curl:latest --restart=Never -it --rm -- sh


Wait until the test-client container starts.

You will now be inside its shell.

Execute:
for i in $(seq 1 20); do
  echo "Request $i"
  curl -s http://web-app-service
  echo
done


What happens here?
1. The test client sends requests to web-app-service.
2. The Service forwards requests to the available Pods.
3. The Pods respond with their individual hostnames.
4. You can observe different Pod hostnames in the output.
This demonstrates load balancing.








nigelpoulton.com


To exit the test client:
exit


Step 9: Test availability
Now we'll check whether the application continues responding.

Create another test client:
kubectl run test-client --image=curlimages/curl:latest --restart=Never -it --rm -- sh


Inside the container, execute:
while true; do
  curl -s http://web-app-service
  echo
  sleep 1
done


This continuously sends requests to the application.

To stop the execution:

Press Ctrl + C.

Then type:
exit


Step 10: Demonstrate scaling
Now we'll increase the number of Pods from 3 to 5.

Run:
kubectl scale deployment web-app --replicas=5


Expected output:
deployment.apps/web-app scaled


Verify:
kubectl get pods


You should now see five running Pods.

Also execute:
kubectl get deployments


Expected:
NAME      READY   UP-TO-DATE   AVAILABLE
web-app   5/5     5            5


Checkpoint 3
 You have successfully demonstrated scaling.
Step 11: Test high availability (optional demonstration)
This is a good additional demonstration.

First, execute:
kubectl get pods


Copy the name of any one Pod.

Delete that Pod:
kubectl delete pod YOUR-POD-NAME


Replace YOUR-POD-NAME with the actual Pod name.

Now execute:
kubectl get pods


You will notice that Kubernetes automatically creates a replacement Pod because the Deployment maintains the desired number of replicas.

This demonstrates self-healing and high availability.
Step 12: Final verification
Run all these commands to verify the experiment:
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pods -o wide


You should be able to demonstrate:
- Three or five running Pods.
- Deployment managing the replicas.
- Service providing a stable endpoint.
- Requests reaching different Pods.
- Replacement of a deleted Pod.
Step 13: Clean up after the experiment
Once your demonstration is complete, execute:
kubectl delete -f service.yaml


kubectl delete -f deployment.yaml


This removes the Kubernetes resources created for the experiment.
Follow this order:
1. First run:
   docker login
2. If login succeeds, try starting Kubernetes again using Settings → Kubernetes → Apply.
3. If Kubernetes still shows the same image-pulling error, run:
   docker pull docker/desktop-containerd-registry-mirror:v0.0.5
Important: This command is troubleshooting for your Docker Desktop issue. It is not part of your handwritten Kubernetes practical procedure.

Don't execute unnecessary commands. Let's first check whether docker login succeeds.
