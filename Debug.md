# Errors

## 500 : Internal Server Error

After login, there is the following error message:

```
500 : Internal Server Error
Failed to reach your server. Please try again later. Contact admin if the issue persists.

You can try restarting your server from the home page.
```

Check, if the permissions of the home directories are set correctly:

```
ls -l /home/

total 8
drwxr-xr-x 2 root    root    4096 Jan 11 11:11 nbgadmin
drwxr-xr-x 2 nbguser nbguser 4096 Jan 11 11:11 nbguser
```

If not, correct the permissions:

```
chown -R nbgadmin:nbgadmin /home/nbgadmin/

ls -l /home/
total 8
drwxr-xr-x 2 nbgadmin nbgadmin 4096 Jan 22 22:22 nbgadmin
drwxr-xr-x 2 nbguser  nbguser  4096 Jan 11 11:11 nbguser
```

# General

## Configuration files

Check, if the configuration files exist:

```
ls -l /mnt/

total 0
lrwxrwxrwx 1 root root 36 Jan 11 11:11 jupyterhub_config.py -> /srv/jupyterhub/jupyterhub_config.py
lrwxrwxrwx 1 root root 41 Jan 11 11:11 nbgrader_config.py -> /opt/conda/etc/jupyter/nbgrader_config.py
```