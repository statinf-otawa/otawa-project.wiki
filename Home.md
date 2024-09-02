![image](https://github.com/statinf-otawa/otawa-project/assets/56157703/40cc0dbb-62eb-46ff-b6cf-767c759048f1)

# OTAWA

[[Supported architectures]]

## Publish the Docker image

This is a developer's guide to deploy this project to the GitHub Container Registry. See https://github.com/orgs/statinf-otawa/packages?repo_name=otawa-project.

1. Get a clean GitHub repository - if unsure, clone anew;
2. Run the following commands:

```sh
docker build . -t otawa-base
docker tag otawa-base:latest ghcr.io/statinf-otawa/otawa-base:ubuntu_jammy-[YYYYMMDD DATE]
docker push ghcr.io/statinf-otawa/otawa-base:ubuntu_jammy-[YYYYMMDD DATE]
docker push ghcr.io/statinf-otawa/otawa-base:latest
```