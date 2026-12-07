build the image
```
docker build -t log-output:1.1 .
```

import the image into k3d
```
k3d image import log-output:1.1 -c <cluster-name>
```

deploy to kubernetes
```
kubectl apply -f deployment.yaml
```