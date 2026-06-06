### Most important to run docker, you must have docker engine which comes via docker desktop.
### So install docker desktop on macos.

<img width="1416" height="594" alt="image" src="https://github.com/user-attachments/assets/01e94c6d-3d4f-4120-82d1-58fe0e31d091" />

### Commands:

list all images : 

```docker ps -a```

### docker-compose tool:

The tool that manages multiple Docker containers together

```
docker-compose up --build -d

up
Start all services defined in docker-compose.yml

--build
Rebuild the Docker images before starting

Useful when you've changed code
Ensures latest code is running
-d
"Detached mode" - run in background

Services run without blocking your terminal
You can continue using the terminal
```

### to check if services are running via docker-compose:

```docker-compose ps```

### View logs of services :

```docker-compose logs -f broker```

### Stop services :

```docker-compose down```

### Restart a service :

```docker-compose restart broker```


## If you don't have docker desktop on your machine :

Use podman as alternative.

1. Install Podman using Homebrew:

brew install podman

2. Initialize Podman machine:

podman machine init
podman machine start

3. Verify installation:

podman --version
podman ps

4. Set up Docker compatibility (optional):

Create a Docker alias to use docker commands with Podman:

echo 'alias docker=podman' >> ~/.bashrc  # or ~/.zshrc for zsh
source ~/.bashrc  # or ~/.zshrc

5. For Docker Compose compatibility:

brew install docker-compose

docker-compose -v


### Check docker compose output:

`cat /tmp/compose-output.log | tail -50`


### Solution: Increase Podman VM memory


# Stop the current machine
podman machine stop

# Remove it (your containers will be lost, but that's okay)
podman machine rm podman-machine-default

# Create a new machine with more memory (4GB instead of 2GB)
podman machine init --memory 4096 --cpus 4 --disk-size 100

# Start the new machine
podman machine start

# Then try docker-compose again
export DOCKER_HOST="unix:///var/folders/mz/zrwrglkx0yl31f6d_qvt4q_40000gn/T/podman/podman-machine-default-api.sock"
docker-compose up -d


