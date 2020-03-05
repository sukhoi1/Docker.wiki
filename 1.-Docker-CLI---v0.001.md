Docker container ls --all
Docker image ls --all
docker images "project/*"

Docker image build --tag project/ch02-dotnet-helloworld .

* docker pull dockeronwindows/ch02-powershell-env
* docker run dockeronwindows/ch02-powershell-env

docker container run --interactive --tty dockeronwindows/ch02-powershell-env

**Static Website:**
* docker image build --build-arg ENV_NAME=TEST --tag project/ch02-static .
* docker container run --detach --publish 80 project/ch02-static .
* docker container ls
* docker container inspect --format '{{.NetworkSettings.Networks.nat.IPAddress}}' 98f7
    * 98f7 is first 4 letters of CONTAINER ID;
    * Result: '172.27.57.244'