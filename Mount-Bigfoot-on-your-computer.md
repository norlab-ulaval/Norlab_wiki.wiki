### 0. Prerequisite
Connect to the ULaval VPN using the [VPN Connection](https://github.com/norlab-ulaval/Norlab_wiki/wiki/VPN-Connection).

### 1. Open your files system

### 2. Double click the search bar or `Ctrl + L` and paste:
```
sftp://<user>@<Bigfoot IP>
```
### 3. You can now use the Bigfoot NAS as a mounted folder using the path
```
/run/user/1000/gvfs/sftp:host=<Bigfoot IP>,user=<user>/
```