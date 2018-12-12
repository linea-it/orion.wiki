# Build the image

```
docker-compose build
```

This will generate a build tag at the end

```
Successfully built b55c4dfd1260
Successfully tagged orion_dashboard:latest
```
# Tag and Push image (example)

```
docker tag orion_dashboard:latest linea/orion:v1
docker push linea/orion:v1
```

Deploy using kubernetes.