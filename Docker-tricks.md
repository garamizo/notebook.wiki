# Docker Tricks

## Create Image

## Create Container

## Execute Command on Running Container

```bash
docker exec -it [container-name]
```

## Restart Previously-Created Container

```bash
docker start [container-name]
```

This is useful when the image lacks a dependency. You can manually solve the dependency, then restart the container.