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
2. Visit Terraform official download page.  https://developer.hashicorp.com/terraform/install?utm_source=chatgpt.com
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
7. https://github.com/vidyashreevvce/devops?utm_source=chatgpt.com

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

