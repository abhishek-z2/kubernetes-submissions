# To-do App

build the docker image
```
docker build -t todo-app
```

import the image into k3d
```
k3d image import todo-app -c <cluster name>
```

deploy to kubernetes
```
kubectl apply -f deployment.yaml
```

