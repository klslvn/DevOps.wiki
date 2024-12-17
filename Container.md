# Docker
## Environment Variable
DOCKER_HOST=ssh://USER@HOST - to connect to remote docker engine
## Files
HOME/.docker/config.json - contains credentials to connect to the registry
## Trivia
Docker desktop consists of Engine, Compose, Kubernetes, Credentials, Snyk<br>
Containers require kernel<br>
Home directory of the host is shared to the container, by default<br>
docker compose supersedes docker-compose<br>
image - binary, libraries that make up the application, ordered collection of root file system changes and parameters to be used with container runtime<br>
container - running instance of an image, restricted process running in the kernel<br>
bash is default for Ubuntu. sh is default for alpine<br>
Container stops when the default process is stopped<br>
bridge (default) network allows container in the same host to communicate<br>
Container can be attached to more than 1 virtual network<br>
docker0 is the default network<br>
nginx:alpine contains ping utility. nginx:latest doesn't<br>
172.17.0.1 is the default gateway<br>
layers - changes in an image over a period of time<br>
Latest layer of an image will have the image id<br>
Refer repository by USER/IMAGE:TAG
