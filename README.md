docker version
docker info
docker

docker container run -d -p 80:80 nginx
docker container run -d -p 80:80 --name=example nginx
docker container ls
docker container stop id..
docker container logs nginx
docker container top example
docker container remove 23j 29f
docker container inspect nginx
docker container stats
docker container start -ai ubuntu

docker image ls

docker container run -it --name proxy nginx bash

docker container exec -it nginx bash

docker pull alpine

docker container port db

docker container inspect --format "{{ .NetworkSettings.IPAddress }}" webhost

docker network ls
docker network inspect bridge
docker network create my_app_net
docker network connect {NETWORK} {CONTAINER}

docker image history {IMAGE_HASH}
docker image tag {SOURCE_IMAGE} {TARGET_IMAGE:TAG}

docker image push {IMAGE}

docker image build -t custom_nginx .

docker image prune -a

docker system prune

docker system df

docker volume create

Pendiente:
docker login
DOCKER_HOST y DOCKER_CONTEXT



docker pull php:7.4-apache
docker images

docker run -it --name php_cont php:7.4-apache /bin/bash
docker stop php_cont
docker rm php_cont

docker build -t php_apache .
docker rmi php_apache
docker run -d --name sapst php_apache

docker run -i --rm --name sapst -v C:/Users/R000/Documents/GitHub/sapst/:/var/www/html/ -p 80:80 php_apache

docker exec -it sapst-mysql-1 bash
mysql -u root -p
show databases;
use sapst;
show tables;
select * from users;
exit;

docker version
docker context --help

docker version
docker run -d -p 8800:80 httpd
docker ps

  <!-- <h6>To identify a container, you can use either CONTAINER ID or CONTAINER NAME</h6> -->

<h2 id="version"> version </h2>
  <pre>
  docker version // show the Docker version information
  </pre>

  <!-- <h2 id="exec"> exec </h2>
  <pre>
  // Execute a command in a running container

  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]

  Aliases:
    docker container exec
    docker exec

  Options:
    -i, --interactive -> Keep STDIN open even if not attached
    -t, --tty -> Allocate a pseudo-TTY

  Examples:
    docker exec -it {CONTAINER} bash
    docker exec -it alpine sh
  </pre>



  <h2 id="images"> images </h2>
  <pre>
  // List images

  docker images [OPTIONS] [REPOSITORY[:TAG]]

  Aliases:
    docker image ls
    docker image list
    docker images
  </pre>



  <h2 id="info"> info </h2>
  <pre>
  docker info // display system-wide information
  </pre>



  <h2 id="inspect"> inspect </h2>
  <pre>
  // Return low-level information on Docker objects

  docker inspect [OPTIONS] NAME|ID [NAME|ID...]

  Options:
    -f, --format string -> Format output using a custom template:
      'json' -> Print in JSON format
      'TEMPLATE' -> Print output using the given Go template.

      Refer to https://docs.docker.com/go/formatting/ for more information about formatting output with templates
  </pre>



  <h2 id="logs"> logs </h2>
  <pre>
  // Fetch the logs of a container

  docker logs [OPTIONS] CONTAINER

  Aliases:
    docker container logs
    docker logs
  </pre> -->



  <!-- <h2 id="network"> network </h2>
  <pre>
  // Manage networks

  docker network {COMMAND} [OPTIONS] NETWORK [NETWORK...]

  Commands: -->
  <!--
    connect -> Connect a container to a network
    create -> Create a network
    disconnect -> Disconnect a container from a network
    -->
  <!-- inspect -> Display detailed information on one or more networks

      Options:
        -f, --format string -> Format output using a custom template:
          'json' -> Print in JSON format
          'TEMPLATE' -> Print output using the given Go template.

          Refer to https://docs.docker.com/go/formatting/ for more information about formatting output with templates
        -v, --verbose -> Verbose output for diagnostics

    ls -> List networks -->
  <!--
      prune -> Remove all unused networks
      rm -> Remove one or more networks
    -->
  <!-- </pre> -->



  <!-- <h2 id="ps"> ps </h2>
  <pre>
  docker ps [OPTIONS] // List containers

  Aliases:
    docker container ls
    docker container list
    docker container ps
    docker ps

  Options:
    -a, --all -> Show all containers (default shows just running)
  </pre>



  <h2 id="rm"> rm </h2>
  <pre>
  // Remove one or more containers

  docker rm [OPTIONS] CONTAINER [CONTAINER...]

  Aliases:
    docker container rm
    docker container remove
    docker rm

  Options:
    -f, --force -> Force the removal of a running container (uses SIGKILL)
  </pre> -->


  <!--
  <h2 id="run"> run </h2>
  <pre>
  // Create and run a new container from an image

  docker run [OPTIONS] image:[IMAGE_VERSION] command [ARGUMENTS]

  Options:
    -d, --detach -> Run container in background and print container ID
    -e, --env [LIST] -> Set environment variables
    --env-file [LIST] -> Read in a file of environment variables
    -i, --interactive -> Keep STDIN open even if not attached
    --name [string] -> Assign a name to the container
    -p, --publish [list] -> Publish a container's port(s) to the host
      {HOST_PORT}:{CONTAINER_PORT}
    -t, --tty -> Allocate a pseudo-TTY
    -v, --volume list -> Bind mount a volume
      {HOST_PATH}:{CONTAINER_PATH}

  Examples:
    docker run -d -p 8080:80 httpd

    docker run --publish 80:80 nginx
    docker run mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw
    docker run -it nginx bash
  </pre>



  <h2 id="start"> start </h2>
  <pre>
  // Start one or more stopped containers

  docker start [OPTIONS] CONTAINER [CONTAINER...]

  Aliases:
    docker container start
    docker start

  Options:
    -a, --attach -> Attach STDOUT/STDERR and forward signals
    -i, --interactive -> Attach container's STDIN

  Examples:
    docker start -ai ubuntu // By default, ubuntu will execute bash
  </pre>


  <h2 id="stats"> stats </h2>
  <pre>
  stats // Display a live stream of container(s) resource usage statistics
  </pre>



  <h2 id="stop"> stop </h2>
  <pre>
  // Stop one or more running containers
  docker stop [OPTIONS] CONTAINER [CONTAINER...]

  Aliases:
    docker container stop
    docker stop

  Options:
    -s, --signal string -> Signal to send to the container
    -t, --time int -> Seconds to wait before killing the container
  </pre>



  <h2 id="top"> top </h2>
  <pre>
  // Display the running processes of a container

  docker top CONTAINER [ps OPTIONS]

  Aliases:
    docker container top
    docker top
  </pre>



   -->

  <!--
  <h2 id="attach"> attach </h2>
  <pre>
  docker attach {container_id | container_name} // attach local standard input, output, and error streams to a running container
  </pre>



  <h2 id="pull"> pull </h2>
  <pre>
  docker pull {image_name} // pull an image from the registry
  </pre>


  <h2 id="rmi"> rmi </h2>
  <pre>
  docker rmi {image_id | image_name } // remove an image
  </pre>
  -->
