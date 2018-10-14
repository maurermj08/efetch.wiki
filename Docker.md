# Docker

The docker can be build using the command:

```
docker build -t efetch -f Dockerfile .
```

It can then be started by using the command:

```
docker run -p 8080:8080 -v $(pwd):$(pwd) -w $(pwd) efetch efetch --address=0.0.0.0
```