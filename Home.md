# Deployment Doc

This section focus on necessary steps to login the VM and controll the CI/CD workflow.

## Virtual Machine

The server runs on Tencent Cloud Beijing Zone. To establish ssh connection, follow the steps:

1. Download the private key to `~/.ssh`, change name to `cpt.pem`.
2. Create or edit the `~/.ssh/config`
    ```
    Host cpt
      Hostname <server-ip-address>
      User ubuntu
      IdentityFile ~/.ssh/cpt.pem
    ```
3. SSH into VM by runing `ssh cpt`

## Docker

Frontend and backend services individually runs on their own container. Before continue to the next session, you should have basic understanding of the following concepts:

- [Docker container](https://docs.docker.com/guides/docker-concepts/the-basics/what-is-a-container/)
- [Docker image](https://docs.docker.com/guides/docker-concepts/the-basics/what-is-an-image/)

Below is a cheat sheet of commonly used commands:

```bash

# List all images
docker images ls

# Delete an image
docker rmi <image-id>

# List all containers
docker ps

# Stop a container
docker stop <container-id>

# Run a container
docker run 
-e <env-var>
-d -p <host-port>:<container-port> <image-id>

# Enter a container and execute commands iteratively
# (we do not have bash installed in the container)
docker exec -it <container-id> sh

# View logs of a container (useful for debugging)
docker logs <container-id>

```

## Nginx

Nginx is used as a reverse proxy to route requests to the frontend and backend services. The configuration file is located at `/etc/nginx/nginx.conf` (you may use `sudo vim` to edit this file). Some useful commands:

```bash
# test the configuration file
sudo nginx -t

# reload the configuration file
sudo systemctl reload nginx
```



## Database and Migration

The database is hosted on a separate server and not accessible from the internet. To access the database, you need to login to the virtual machine and access the database server through the internal network.

There are two ways to access the database:

1. Use mysql client to connect to the database server
    ```bash
    mysql -h <database-server-ip> -u <username> -p
    ```
2. Take advantage of the Django ORM to interact with the database. To run Django commands, you need to execute the command in the Django container. First, enter the Django container by running `docker exec -it <container-id> sh`, then start the Django shell by running `python3 manage.py shell`. Then you can interact with the database using Django ORM like in IDLE. You can also run Django commands like `python3 manage.py migrate` in the Django container.

A note on migration: when you make changes to the models, you need to create a migration file and apply the migration to the database. To create a migration file, run `python3 manage.py makemigrations`. To apply the migration, run `python3 manage.py migrate`. This commands are not included in the CI/CD workflow to prevent accidental changes to the database schema. Thus, when changing the models, it is recommended to set default values for new fields.

## CI/CD

CI/CD is implemented using GitHub Actions. The workflow file is located at `.github/workflows/main.yml` (for both frontend and backend repos). The workflow is triggered on push to the `production` branch. The workflow consists of the following steps:

1. Checkout the code
2. Build the Docker image
3. Push the Docker image to GitHub Container Registry (ghcr.io)
4. SSH into the VM and pull the latest image
5. Stop the existing container and run the new container

### Secrets and Environment Variables

The secrets and environment variables are stored in the GitHub repository settings. Whenever a secret or environment variable is added or changed, the workflow file, dockerfile, and the repository settings should be updated to reflect the changes. The secrets and environment variables are passed to the Docker container as environment variables. For frontend variables that start with `NEXT_PUBLIC_`, they are used at build time. For backend variables, they are used at runtime. Please check the Actions tab for the latest workflow runs and logs.
