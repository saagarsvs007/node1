# 



## Deployment Information

- **Namespace**: node1
- **Application Port**: 
- **Service Port**: 
- **Replicas**: 

## Local Development

````bash
npm install
npm start
````
## Deployment

This application is automatically deployed to AKS via GitHub Actions when changes are pushed to the main branch.

### Access the Application

After deployment, the application will be accessible at:

http://LOADBALANCER_IP:

Check the GitHub Actions workflow for the exact URL.

## Kubernetes Commands

````bash
# Check pod status
kubectl get pods -n node1 -l app=

# View logs
kubectl logs -n node1 -l app= --tail=100 -f

# Get service details
kubectl get service -service -n node1

# Scale deployment
kubectl scale deployment/ --replicas=3 -n node1
````

## Environment Variables

- `PORT`: Application port (default: )
- `NODE_ENV`: Node environment (production)