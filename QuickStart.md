### Quick Start

The information on this page has been designed to get the **ewsdocker/debian-pull-gallery** container built as quickly as possible.  

____  

**Installing ewsdocker/debian-pull-gallery**  

The following scripts will download the selected **ewsdocker/debian-pull-gallery** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The _default_ values will install all directories and contents in the **docker host** user's home directory (refer to [Mapping docker host resources to the docker container](https://github.com/ewsdocker/debian-pull-gallery/wiki/QuickStart#mapping)),  

____  
**ewsdocker/debian-pull-gallery:latest**  
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-pull-gallery-latest:/root \
               -e LMSBUILD_VERSION=latest \
               --name=debian-pull-gallery-latest \
           ewsdocker/debian-pull-gallery:latest lms-setup  

____  
**ewsdocker/debian-pull-gallery:9.5.0**  
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-pull-gallery-9.5.0:/root \
               --name=debian-pull-gallery-9.5.0 \
           ewsdocker/debian-pull-gallery:9.5.0 lms-setup  

____  
  
Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root<br>&nbsp;</td>
   <td>~/.config/docker/debian-pull-gallery-9.5.0 or<br>
       ~/.config/docker/debian-pull-gallery-latest
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  

<ul>
<table border=1>
 <thead>
  <tr>
   <th width=25%>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td><br>&nbsp;&nbsp;set to the same value as /usrlocal<br>&nbsp;&nbsp;&nbsp;(used only for <b>lms-setup</b>)<br><br></td>
  </tr>

  <tr>
   <td>LMSBUILD_VERSION</td>
   <td><br>Required if a re-tagged version is being installed<br><br><b><u>For Example</u>:</b><br>&nbsp;&nbsp;<b>docker tag ewsdocker/debian-pull-gallery:9.5.0 ewsdocker/debian-pull-gallery:latest</b>.<br><br>Set to the value of the new <b>docker tag</b><br>&nbsp;&nbsp;e.g. - <b>-e LMSBUILD_VERSION=latest</b>.<br><br></td>
  </tr>

 </tbody>
</table>
</ul>  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

+ the executable scripts have been copied to **~/bin**;  
+ the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;  
+ the associated **debian-pull-gallery-"version"** execution script(s) (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names.  

____  

**Execution scripts**  

**ewsdocker/debian-pull-gallery:latest**
  
    docker run -v /etc/localtime:/etc/localtime:ro \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /media/sf_ImageDownloads:/data \
               -v /media/sf_ImageDownloads/url-lists:/batch \
               -v ${HOME}/.config/docker/debian-pull-gallery-latest:/root \
               --name=debian-pull-gallery-latest \
           ewsdocker/debian-pull-gallery:latest  

____  
**ewsdocker/debian-pull-gallery:9.5.0**
  
    docker run -v /etc/localtime:/etc/localtime:ro \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v ${HOME}/Pictures:/data \
               -v ${HOME}/Pictures/url-lists:/batch \
               -v ${HOME}/.config/docker/debian-pull-gallery-9.5.0:/root \
               --name=debian-pull-gallery-9.5.0 \
           ewsdocker/debian-pull-gallery:9.5.0  

____  
<a name="mapping"></a>  

**Mapping docker host resources to the docker container**  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between <b>docker run</b> commands.  

<ul>
<table border=1>
 <tbody>
  <tr>
    <td><b>/data</b></td>
    <td>
      Maps the <b>/data</b> directory on the docker <i>container</i> to the user-defined <b>Pictures</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/Pictures:/data</b>
      <br><br>
      will map the <b>/data</b> directory on the docker <i>container</i> to the user's <b>~/Pictures</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/batch</b></td>
    <td>
      Maps the <b>/batch</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/Pictures/url-lists:/batch</b>
      <br><br>
      will map the <b>/batch</b> directory on the docker <i>container</i> to the <b>~/Pictures/url-lists</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  
**Persistence**  

In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-pull-gallery-"version":/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-pull-gallery-"version"** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
**Timestamps**  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
**About the X11 Server / GUI Stack**  

The **ewsdocker/debian-pull-gallery** image is built on the [ewsdocker/debian-openjre](https://github.com/ewsdocker/debian-openjre/wiki) docker image, which is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image. These two docker images provide the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-pull-gallery/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-pull-gallery/wiki/EdgeTesting)  
