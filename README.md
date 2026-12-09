# lab
Experiment 5: Container Orchestration and Scaling with Kubernetes
kubectl get nodes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pods -o wide
kubectl describe service web-app-service
4. Testing Load Balancing
kubectl run test-client --image=curlimages/curl --restart=Never -it --rm -- sh
Inside the test client, execute:
for i in $(seq 1 20); do
    echo "Request $i"
    curl -s http://web-app-service
    echo
done
Exit:
exit
5. Testing Application Availability
kubectl get pods
kubectl run test-client --image=curlimages/curl --restart=Never -it --rm -- sh
Inside the test client, execute:
while true; do
    curl -s http://web-app-service
    echo
    sleep 1
done
Press Ctrl + C to stop.

Then:
exit
6. Testing Scaling
kubectl scale deployment web-app --replicas=5
kubectl get pods
kubectl get deployments
7. Testing High Availability
kubectl get pods
kubectl delete pod <pod-name>
Replace <pod-name> with an actual Pod name.

Verify replacement:
kubectl get pods
9. Clean Up
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml

Infrastructure as Code (IaC) using Terraform
Part 1: Step-by-step execution
Step 1: Download Terraform
1. Open your browser.
2. Visit Terraform official download page.
3. Download the Windows AMD64 ZIP file.
4. Create a folder named Terraform in your C drive.
5. Extract the downloaded ZIP file into that folder.
Step 2: Set the environment variable
1. Search for Edit the system environment variables in Windows.
2. Click Environment Variables.
3. Under User variables or System variables, select Path.
4. Click Edit → New.
5. Add:
C:\Terraform


6. Click OK on all windows.

Testing: Open Command Prompt and execute:
terraform -version


If the Terraform version appears, installation is successful.
Step 3: Start Docker Desktop
1. Open Docker Desktop.
2. Wait until the Docker Engine is running.
3. Keep Docker Desktop running throughout the experiment.
Testing:
docker ps


If the command executes successfully, Docker is accessible.
Step 4: Get the Terraform project code
1. Open the GitHub repository mentioned in your notes:
   DevOps GitHub repository
2. Open the main.tf file.
3. Copy the code.
Step 5: Create the Terraform project
1. Create a folder named Terraform on your Desktop.
2. Open that folder in VS Code.
3. Create a new file named:
main.tf


4. Paste the copied Terraform code.
5. Save the file using Ctrl + S.
Important: Before execution, check the port mapping in main.tf. Your notes mention changing port 8070 to 8000. Make sure the final configuration uses the intended port.
Step 6: Execute Terraform commands
Open the VS Code terminal inside the project folder.

Execute these commands in the given order.

1. Initialize Terraform
terraform init


Downloads the required provider plugins and initializes the working directory.

2. Format the code
terraform fmt


Formats the Terraform configuration.

3. Validate the configuration
terraform validate


Checks whether the configuration is syntactically valid.

4. Preview the infrastructure
terraform plan


Displays the infrastructure changes Terraform intends to perform.

5. Create the infrastructure
terraform apply


When prompted, type:
yes


Terraform creates the Docker resources specified in main.tf.
Step 7: Verify the running container
Execute:
docker ps


You should see a running container named:
my-nginx


Check the browser:
Expected browser output
http://localhost:8000









thenewstack.io


You should see the Nginx Welcome page.

Note about ports: Your original configuration used 8070. After changing the external port to 8000, use localhost:8000. The old URL localhost:8070 will no longer be the correct one.
Step 8: Check Terraform state
Execute:
terraform state list


Displays the resources managed by Terraform.

Then:
terraform show


Displays the current infrastructure state and its configuration details.
Step 9: Destroy the infrastructure
Execute:
terraform destroy


When prompted, type:
yes


Terraform deletes the resources it created.

Testing:
docker ps -a


Check that the my-nginx container is no longer present as a running or existing container.

Part 2: Complete command sequence for your practical
You can follow this order directly in your lab.
Order	Command	Purpose
1	terraform -version	Check installation
2	docker ps	Check Docker
3	terraform init	Initialize
4	terraform fmt	Format code
5	terraform validate	Validate code
6	terraform plan	Preview changes
7	terraform apply	Create infrastructure
8	docker ps	Verify container
9	terraform state list	List resources
10	terraform show	Display state
11	Open http://localhost:8000	Test webpage
12	terraform destroy	Delete infrastructure
13	docker ps -a	Verify deletion

