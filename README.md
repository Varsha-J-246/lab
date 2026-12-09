# lab
Experiment 5: Container Orchestration and Scaling with Kubernetes
Procedure
//deployment.yaml
  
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



//service.yaml
  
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


Check whether Kubernetes is connected:
kubectl get nodes

Step 6: Deploy the application
Run these commands one by one:

Command 1: Apply Deployment
kubectl apply -f deployment.yaml
Command 2: Apply Service
kubectl apply -f service.yaml
Step 7: Verify the Pods
Run:
kubectl get pods
Now run:
kubectl get deployments
Check Services:
kubectl get services
Check detailed Pod information:
kubectl get pods -o wide
Step 8: Demonstrate load balancing
This is an important step because your lecturer can see the application responding through the Kubernetes Service.

First, create a test client:
kubectl run test-client --image=curlimages/curl:latest --restart=Never -it --rm -- sh
Execute:
for i in $(seq 1 20); do
  echo "Request $i"
  curl -s http://web-app-service
  echo
done
This demonstrates load balancing.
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
