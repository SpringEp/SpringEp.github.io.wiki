# Docker Mounts

There are 3 ways to add additional storage to Docker containers:
1) bind mounts
2) volumes
3) tmpfs


When we are creating a new container, we add the option --mount type=bind/volume/tmpfs

For example:
  
    docker run -d --name nginx-mount \
    --mount type=bind,src=/home/spring/example.conf,dst=/etc/nginx/conf.d/default.conf \
    -p 8080:80 (-p host-port:container-port)
    nginx:latest (name-of-the-image:tag)
 
 **src** directive points to the location on the host's file system, while **dst** defines where on the container's file system tree will the **src** be mounted. ( important: **dst** is a mounting point on the container)

## Bind mounts

Bind mounts can be mounted as **readonly**, by using readonly=true. For example:

    docker run -d --name nginx-mount-ro \
    --mount type=bind,src=/home/spring/example.log,dst=/var/log/nginx/custom.host.access.log,readonly=true
    -p 8080:80
    nginx:latest

When we add the bind mount to a mounting point that already contains some files (e.g. location for the Nginx config files already has some default values written there), bind mount will overwrite it.

### Why we shouldn't use bind mounts?

Bind mounts have several disadvantages. First, they make the container dependant on the specific host's file system, which makes them difficult to be moved around. Second, if we have several instances of any DB image running with the same configuration (they share the configuration which specifies the mount point for the storage), there will be a conflict between these containers because they'll be trying to write to the same location on the host's FS.

### When should we use bind mounts?

That's a good question. I'm not sure if you should use it at all. The book says "workstations, machines with specialized concerns, or in systems combined with more traditional configuration management tooling"