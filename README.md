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

