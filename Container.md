# Docker
## Dockerfile
FROM - to specify the base image, mandatory<br>
ENV VARIABLE VALUE - to specify an environment variable<br>
RUN - to run a command during the build<br>
EXPOSE N - to listen on the port<br>
CMD [ “COMMAND”, “ARGUMENT” ] - to run during container creation, default process<br>
WORKDIR DIRECTORY - to change the working directory<br>
COPY LOCAL_FILE REMOTE_FILE - to copy the file from the host to the container<br>
COPY . . - to copy all files in the current directory to the container<br>
VOLUME DIRECTORY - to identify the directory used by volume<br>
USER N:N - to use non-root user
## Environment Variable
DOCKER_HOST=ssh://USER@HOST - to connect to remote docker engine
## Files
HOME/.docker/config.json - contains credentials to connect to the registry<br>
docker-compose.yml - contains details about services, volumes, networks. v2 is used for local, v3 is used for clusters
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
Refer repository by USER/IMAGE:TAG<br>
Bind mounts cannot be specified in the Dockerfile<br>
nginx main process runs as root (UID 0), subprocess runs as nginx (UID 101)