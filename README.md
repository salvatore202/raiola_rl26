# raiola_rl26

ROS 2 Humble development environment for the Robotics Lab 2026 course (Classwork 0), based on Docker.

The container runs as a non-root user, and the `src/` folder of this repository is mounted as the `src` folder of the ROS 2 workspace. The code therefore stays on the host when the container is removed.

## Repository structure

```text
raiola_rl26/
├── README.md
├── docker_scripts/
│   ├── Dockerfile                # Image definition: ROS 2 Humble, Gazebo, Nav2, ros2_control
│   ├── docker_build_image.sh     # Builds the image
│   ├── docker_run_container.sh   # Starts a container from the image
│   └── docker_connect.sh         # Opens another shell in the container
└── src/                          # Mounted at /home/user/ros2_ws/src
```

## 1. Prerequisites

- Linux: native Ubuntu, WSL2 or a virtual machine
- An internet connection and several GB of free disk space

### Install Git and xhost

`xhost` is used by the scripts to let the container open graphical windows.

```bash
sudo apt-get update
sudo apt-get install -y git x11-xserver-utils
```

### Install Docker

Skip this step if `docker --version` already works.

```bash
# Add Docker's official GPG key
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Use Docker without sudo

```bash
sudo groupadd -f docker
sudo usermod -aG docker $USER
```

Log out and log in again, then check the installation:

```bash
docker run --rm hello-world
```

## 2. Clone the repository

Clone it into your home directory, because the run script looks for the shared folder there:

```bash
cd ~
git clone https://github.com/salvatore202/raiola_rl26.git
cd ~/raiola_rl26
chmod +x docker_scripts/*.sh
```

## 3. Build the image

Run the build from inside `docker_scripts/`, where the `Dockerfile` is, and without `sudo`:

```bash
cd ~/raiola_rl26/docker_scripts
./docker_build_image.sh rl26_image
```

The argument is the image name. The first build can take a while. When it ends, check that the image exists:

```bash
docker images rl26_image
```

## 4. Run the container

```bash
cd ~/raiola_rl26/docker_scripts
./docker_run_container.sh rl26_image rl26_container raiola_rl26/src
```

| Argument | Value | Meaning |
|---|---|---|
| 1 | `rl26_image` | Image to start |
| 2 | `rl26_container` | Name given to the container |
| 3 | `raiola_rl26/src` | Host folder to mount, **relative to your home directory** |

The terminal is now inside the container, in `/home/user/ros2_ws`.

## 5. Open another terminal in the container

Keep the container running and, from a new terminal on the host:

```bash
cd ~/raiola_rl26/docker_scripts
./docker_connect.sh rl26_container
```

## 6. Verify the setup

### ROS 2 and user

Inside the container:

```bash
whoami               # Expected output: user
echo $ROS_DISTRO     # Expected output: humble
ros2 pkg list        # Prints the list of installed packages
```

### Volume persistence

1. Inside the container, create a test file and exit:

   ```bash
   touch /home/user/ros2_ws/src/test_persistence.txt
   exit
   ```

2. Close any other shell attached to the container. The container is started with `--rm`, so it is removed automatically when the terminal opened in step 4 exits, and `docker rm` is not needed. On the host, check that it is gone:

   ```bash
   docker ps -a --filter name=rl26_container
   ```

   No container should be listed.

3. Check that the file is still on the host:

   ```bash
   ls ~/raiola_rl26/src/test_persistence.txt
   ```

   If the file is listed, the code persists across container lifecycles.

4. Delete the test file:

   ```bash
   rm ~/raiola_rl26/src/test_persistence.txt
   ```

## Troubleshooting

| Problem | Solution |
|---|---|
| The build script only prints `Usage: ... [IMAGE_NAME]` | Add the image name: `./docker_build_image.sh rl26_image` |
| `Dockerfile` not found during the build | Run the script from inside `docker_scripts/` |
| `permission denied` on the Docker socket | Add your user to the `docker` group, then log out and log in again |
| `src` is empty inside the container | Check that the third argument of the run script is relative to your home directory |
| Packages installed with `apt` disappear | The container is removed on exit: add them to the `Dockerfile` and rebuild the image |
