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

Experiment 8: Automated Docker Image Lifecycle within Jenkins Pipeline
2. Step-by-step execution
Step 1: Login to required platforms
1. Open Docker Desktop and log in.
2. Login to your GitHub account.
3. Open Jenkins.
4. Make sure your GitHub repository containing the Docker project is available.
Step 2: Create a local Docker Registry
1. Create a folder on your Desktop and open it in VS Code.
2. Open the VS Code terminal.
3. Execute: docker run -d -p 5000:5000 --restart=always --name local-registry registry:2
4. Open your browser and enter:http://localhost:5000/v2/_catalog
Step 3: Create a Jenkins Pipeline
1. Open Jenkins in your browser.
2. Click New Item.
3. Enter the item name: devops.
4. Select Pipeline.
5. Click OK.
Step 4: Configure Pipeline
In the Jenkins configuration page:
A. Build Triggers
- Select GitSCM polling / Poll SCM as specified in your notes.
B. Pipeline
Select:Pipeline script from SCM
Configure the following:
Field	Value
SCM	Git
Repository URL	https://github.com/Varsha-J-246/Jenkins-Docker-CI
Branch	*/main
Script Path	Jenkinsfile
Click:Apply -> Save
Step 5: Check Python path (as mentioned in your notes)
Before building, open CMD and execute:
1. Check Python version : python --version
   2.Find Python installation path : where.exe python
   C:\Users\admin\AppData\Local\Programs\Python\Python313\python.exe
Step 6: Build the Jenkins Pipeline
1. Open your devops Jenkins job.
2. Click Build Now.
3. Open Build History.
4. Click the latest build number.
5. Select Console Output to observe the execution.
Step 7: Verify Docker images in the local registry
Open your browser and enter:http://localhost:5000/v2/abh-app/tags/list
Open CMD or VS Code terminal.

Execute:docker pull localhost:5000/varsh-app:3


Experiment: Automated Functional Testing using Selenium and Java
3. Step-by-step execution
Step 1: Create a Maven project
1. Open your browser.
2. Search for Maven Repository : https://mvnrepository.com/?utm_source=chatgpt.com
3. Open Maven Repository.
4. Search for selenium-java.
5. Click the org.seleniumhq.selenium:selenium-java dependency.
6. Select version 4.34.0, as written in your notebook.
7. Copy the Maven dependency.
Step 2: Create a Maven project in Eclipse
1. Open Eclipse.
2. Click File → New → Maven Project.
3. Click Next.
4. In the filter, enter:
org.apache.maven.archetypes quichstart 1.1
5. Select maven-archetype-quickstart.
6. Click Next.
7. Enter the following:
Field	Value
Group Id	exp99
Artifact Id	exp99
Version	Default
Packaging	jar

Click Finish.

Wait until the project is created successfully.

Expected result
 Maven project named exp99 is created in Eclipse.
Step 3: Add Selenium dependency
1. Open the project.
2. Find pom.xml.
3. Open it.
4. Inside the dependencies section, paste the Selenium dependency copied from Maven Repository.
5. Save the file using Ctrl + S.
Maven automatically downloads the required Selenium libraries.

Build Success means the project dependencies have been downloaded and the project is ready.
Step 4: Create the Java class
1. Expand src/main/java.
2. Right-click the package exp99.exp99.
3. Select New → Class.
4. Enter class name:
Selenium
5. Tick the public static void main(String[] args) option.
6. Click Finish.
Now write the Selenium program.
