# Running jobs

As users do not have root access on the Mamba Server, every project should be ran in a container. We recommend using [podman](https://podman.io/).

First, on your host machine, write a `Dockerfile` to run your project inside a container.
Then, build and test that everything works on your machine before testing it on the server.

We recommend putting your data in a directory and to symlink it to the `data` folder of your project.
We describe here how to add volumes to avoid copying the data in the container.

```bash
# Build the image
buildah build --layers -t myproject .

# Run docker image
export CONFIG=path/to/config> # for example `config/segsdet.yaml`
export CUDA_VISIBLE_DEVICES=0 # or `0,1` for specific GPUs, will be automatically set by SLURM

podman run --gpus all --rm -it --ipc host \
  -v .:/app/ \
  -v /app/data \
  -v ./data/coco/:/app/data/coco \
  -v /dev/shm:/dev/shm \
  myproject bash -c "python3 tools/train.py $CONFIG --gpu $CUDA_VISIBLE_DEVICES"
```

After you verified everything works on your machine, copy the code on the server and write a Slurm job script.

```bash
#!/bin/bash
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=16
#SBATCH --time=10-00:00
#SBATCH --job-name=$NAME
#SBATCH --output=%x-%j.out

cd ~/myproject || exit
buildah build --layers -t myproject .

export CONFIG=path/to/config> # for example `config/segsdet.yaml`

# Notice there is no -it option
podman run --gpus all --rm --ipc host \
  -v .:/app/ \
  -v /app/data \
  -v ./data/coco/:/app/data/coco \
  -v /dev/shm:/dev/shm \
  myproject bash -c "python3 tools/train.py $CONFIG --gpu $CUDA_VISIBLE_DEVICES"
```

Then, you can queue the job using `sbatch job.sh` and see the queued jobs using `squeue`.
For an easier experience, you can use [willGuimont/sjm](https://github.com/willGuimont/sjm).
After you've verified this works, use the following code to kill the container when the slurm job stops.

```bash
# Notice the -d option to detach the process, and no -it option
container_id=$(
  podman run --gpus all --rm -d --ipc host \
  -v .:/app/ \
  -v /app/data \
  -v ./data/coco/:/app/data/coco \
  -v /dev/shm:/dev/shm \
  myproject bash -c "python3 tools/train.py $CONFIG --gpu $CUDA_VISIBLE_DEVICES"
)

stop_container() {
  podman logs $container_id
  podman container stop $container_id
}

trap stop_container EXIT
echo "Container ID: $container_id"
podman wait $container_id
```

You can then run the job using:

```bash
sbatch job.sh
```

And see the running jobs using:

```bash
squeue
```

# Remote connection

1. SSH and X11 forwarding with GLX support

    First make sure X11 forwarding is enabled server side.
Check these two lines in `/etc/ssh/sshd_config`
    ```
    X11Forwarding yes
    X11DisplayOffset 10
    ```
    If they were not, enable them and restart sshd
    ```
    sudo systemctl restart sshd
    ```
    Make sure `xauth` is available on the server or install it
    ```
    sudo dnf install xorg-x11-xauth
    ```
    Next install basic utilities to test GLX and Vulkan capabilities on the server. We'll need them to benchmark the remote connection's performance.
    ```
    sudo dnf install glx-utils vulkan-tools
    ```

    If you encounter problems, make sure on the client-side the server is allowed to display.\
    Make sure the ip of the server is valid. + to add - to remove from the trusted list.
    ```
    xhost + 132.203.26.231
    ```

    Connect to the server from your client using ssh.\
    Use the options -X  or -Y to redirect X11 via the ssh tunnel. The redirection works despite the fact that the server is headless. But Xorg must be installed.\
    The -X option will automatically update the DSIPLAY env variable.
    Note: the ip of the server is subject to change, make sure to have the last updated.
    ```
    ssh -X user@132.203.26.231
    ```
 
    Test that X redirection is working by executing a simple X graphical application.
    ```
    $ xterm
    ```

    Test GLX support with `glxinfo`
    ```
    glxinfo
    ```

    Test what GLX implementation is used by default
    ```
    $ glxinfo | grep -i vendor
    server glx vendor string: SGI
    client glx vendor string: Mesa Project and SGI
        Vendor: Mesa (0xffffffff)
    OpenGL vendor string: Mesa
    ```

    Check both NVidia and Mesa implementations work for GLX passthrough.
    ```
    __GLX_VENDOR_LIBRARY_NAME=nvidia glxinfo | grep -i vendor
    __GLX_VENDOR_LIBRARY_NAME=mesa glxinfo | grep -i vendor
    ```
    
    Choose the best implementation between Nvidia and Mesa.\
    On Nvidia GPUs NVidia's implementation gives the best results.
    ```
    export __GLX_VENDOR_LIBRARY_NAME=nvidia
    glxgears
    ```

    For Vulkan aplications the process is similar
    ```
    vulkaninfo
    VK_DRIVER_FILES="/usr/share/vulkan/icd.d/nvidia_icd.x86_64.json" vkcube
    ```