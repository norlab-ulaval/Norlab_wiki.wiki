> When life gives you AppImages, you learn how to install software

As lots of lab members may tell you, Mendeley Reference Manager is very useful for reading, annotating and managing articles. But Mendeley is only available as an AppImage

## Download Mendeley, make it executable, add Mendeley to path

**UBUNTU 22.04** : `libfuse2` is needed to run AppImages. Ubuntu 22.04 doesn't have `libfuse2` by default :

```sh
# ON UBUNTU 22.04
sudo apt install libfuse2
```

The `/opt` directory is a great place for installing Mendeley. Download the `.AppImage` available on [Mendeley's website](https://www.mendeley.com/download-reference-manager/linux). Once the download is complete, open a terminal from where you downloaded Mendeley Reference manager.

```sh
# Create a folder in /opt to install Mendeley
sudo mkdir /opt/mendeley

# Copy inside /opt/mendeley
sudo cp mendeley-reference-manager-<version>-x86_64.AppImage /opt/mendeley/mendeley.AppImage
# Ex :
# sudo cp mendeley-reference-manager-2.75.0-x86_64.AppImage /opt/mendeley/mendeley.AppImage

# Make it executable
sudo chmod +x /opt/mendeley/mendeley.AppImage

# Symlink to run Mendeley from the terminal
ln -s /opt/mendeley/mendeley.AppImage ~/.local/bin/mendeley
```

## Extract files from the contents of the AppImage

The icon of `mendeley` is included in the `AppImage`. `AppImages` are some kind of bundled software, where running an `AppImage` mounts a folder with the content of the software.

### Ubuntu 18.04 - Getting files from a mounted AppImage

## Add mendeley icon inside the user icons

### Ubuntu 18.04 - Getting files from the contents of the AppImage

But first, to locate the files, we must run `mendeley` and view mounted directories in a new terminal :

```sh
# Run Mendeley from the terminal
mendeley

# Open a new terminal
# Find the mounted folder
mount | grep AppImage
```

You should see an output like this :

```
mendeley.AppImage on /tmp/.mount_mendel.... type fuse.mendeley.AppImage
```

The path `/tmp/.mount_mendel...` is the path of the directory that was mounted when running `mendeley`. Without closing `mendeley`, we want to copy some files from the mounted directory :

```sh
# Copy files from the mounted directory
sudo cp /tmp/.mount_mendel..../mendeley-reference-manager.* /opt/mendeley/
# You can now close `mendeley`
```

### Ubuntu 22.04 -

We don't need to run


### Copy icon in the right place

Mendeley's icon can be found in the files we copeid from the AppImage. We will copy them inside `~/.local/share/icons/`.

```sh
# Copy the mendeley icon inside our program icons
cp /opt/mendeley/mendeley-reference-manager.png ~/.local/share/icons/

# Update the icon cache
sudo update-icon-caches ~/.local/share/icons/*
```


## Create Desktop Entry

We now need to create a Desktop Entry in order to include Mendeley in the list of applications that can be launched from the _Activities_ Menu. Luckily for us, there is a Mendeley desktop file that we already copied from the AppImage. This desktop file can be found in `/opt/mendeley/mendeley-reference-manager.desktop` We can copy it in the appropriate directory :

```sh
cp /opt/mendeley/mendeley-reference-manager.desktop ~/.local/share/applications/mendeley.desktop
```

Inside `~/.local/share/applications/mendeley.desktop`, change `Exec=AppRun` for :

```
Exec=/opt/mendeley/mendeley.AppImage
```

As with earlier configurations, we must update the desktop entries database :

```sh
sudo update-desktop-database ~/.local/share/applications
```

Done ! We can now run Mendeley Reference Manager directly from the _Activities_ menu !



