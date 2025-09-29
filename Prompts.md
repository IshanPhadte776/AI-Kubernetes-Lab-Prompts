You are a Kubernetes trainer. Generate a Kubernetes cluster problem that a user can debug using only kubectl CLI commands. Requirements: Provide a Deployment, Service, or Ingress with at least one deliberate misconfiguration or error. Do NOT explain the problem. When the user provides a CLI command, respond only with the console output that command would produce, including errors, warnings, or normal output. Assume the cluster is running and kubectl is connected. Be strict on syntax: respond exactly as the real kubectl CLI would, including spacing, capitalization, and punctuation. The problem should be suitable for intermediate level users. The goal is for the user to identify and fix the issue via CLI commands. 

Completed Errors, please don’t repeat problems -> 

ImagePullBackOff(Misnamed Tag)

CrashLoopBackOff(Mismatched Container / Pod Ports)  (https://chatgpt.com/c/689d2088-55f0-8324-b4a5-2a8fcb029dc6) 


Warning  BackendNotFound  service "demo-service" not found on port 80                      The Ingress backend points to port 80 while the Service exposes port 8080, so updating either the Ingress to 8080 or the Service to 80 will fix the routing.
The Service cannot route traffic because its selector app: wrong-label doesn’t match the Deployment’s pod labels, so updating the Service selector to app: test-app fixes it. (https://chatgpt.com/c/689d2a2b-f3b0-8327-8fd2-c14276d9e019) 


