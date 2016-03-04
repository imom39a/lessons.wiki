#### Helpful docker-compose commands

- Create the docker containers and start the docker compose setup:

```docker-compose up```

- Start the existing docker containers (fails if up hasn't been run first to create the containers):

```docker-compose start```

- Stop the existing docker containers (fails if up hasn't been run first to create the containers):

```docker-compose stop```

- Show all console output from all running containers in the compose setup:

```docker-compose logs```

- Show all console output from a single container (container names are predix-core, predix-proxy, or predix-mysql as of now):

```docker-compose logs <container_name>```

- If you do a git pull and there are changes to either a container Dockerfile or to a conf file that is included in the container, this command will rebuild the container with the new changes:

```docker-compose build <container_name>```

- If you want to remove your containers for whatever reason, run the following:

```docker-compose rm```

#### Helpful docker commands

- List all running docker containers:

```docker ps```

- List all docker containers, running or stopped:

```docker ps -a```

- Start a bash shell connected to a running container:

```docker exec -it <container_name> bash```

- Copy files from a running container:

```docker cp <container_name>:<path inside container> <local_path>```

- Copy files to a running container:

```docker cp <local_path> <container_name>:<path inside container>```

 - For example, to copy the predix main log to your current local folder, run the following:

```docker cp docker-container-name:/predix/predix-core/kernel/log/dsp.log .```