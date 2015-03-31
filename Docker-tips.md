##### 1. Error opening terminal: unknown. 
[https://github.com/docker/docker/issues/9299](https://github.com/docker/docker/issues/9299)

Workaround:

    1. Enter container with docker exec.
    1. Run command: export TERM=xterm
##### 2. Get http:///var/run/docker.sock/v1.17/containers/json: dial unix /var/run/docker.sock: no such file or directory. Are you trying to connect to a TLS-enabled daemon without TLS?

`$(boot2docker shellinit)   `

##### 3. Connect to container:

`docker exec -i -t %container_id% bash`