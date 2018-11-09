### Command-line Interface

**Setting the Command-line Interface**  

To do this,  

<ol>
  <li>If the container is not currently running, start (or restart) the <b>ewsdocker/debian-pull-gallery</b> container;</li>  
  <li>After the <b>ripme</b> interface is presented, return to the docker <i>host</i> console (where the container was started) and enter the following docker <i>exec</i> command:</li>  

    docker exec -it debian-pull-gallery-"version" /bin/bash  

For example, to connect to the container named <b>debian-pull-gallery-9.5.5</b>, the command would be  

    docker exec -it debian-pull-gallery-9.5.5 /bin/bash

  <li>When the startup has completed, a command prompt (<b>#</b>) will be presented.</li>  
  <li>The default user is <b>root</b>, and the default directory will be <b>/root</b> (which may have been re-mapped to a docker <i>host</i> folder by the docker <i>run</i> command).</li>  
  <li>To exit the command-line interface, type <b>exit</b> at the command prompt.</li>  
</ol>  

____  

**Persisting Container Modifications**  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).  

____  


[Bleeding-edge Testing&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-pull-gallery/wiki/EdgeTesting)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>&nbsp;&nbsp;Docker Tags](https://github.com/ewsdocker/debian-pull-gallery/wiki/DockerTags)  
