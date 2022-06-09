### Introduction
SummerHouse is intended as a training resource that is very easy to install, configure and use, taking advantage of all the ease of use that a tool such as DDEV can provide to deploy projects in local environments. Therefore, this does not have many prerequisites. You can use SummerHouse in Linux environments and specifically in Debian / Ubuntu. When you're in Debian / Ubuntu (you can use hardware virtualization if you need it) just by doing a local copy and then launch the platform using [DDEV, the containerization tool based in Docker](https://ddev.readthedocs.io/en/stable/). As **prerequisites**, You just need to have [Git](https://git-scm.com/) and DDEV ([Docker](https://www.docker.com/get-started/), [Docker-Compose](https://docs.docker.com/compose/)) installed on your system. 

### Pre-Requisites
SummerHouse requires the next resources:   
* [Git](https://git-scm.com/)  
* [Docker](https://www.docker.com/get-started/)  
* [Docker-Compose](https://docs.docker.com/compose/)  
* [DDEV](https://ddev.readthedocs.io/en/stable/)   

**If you don't have the prerequisites installed in your host system**, or maybe you are testing from a clean virtual machine, you can install the resource from a installer script created and commited to the repository. The installer script is here:  
[https://raw.githubusercontent.com/davidjguru/summerhouse/main/scripts/installing_docker_dockercompose_ddev](https://raw.githubusercontent.com/davidjguru/summerhouse/main/scripts/installing_docker_dockercompose_ddev)

Just download or copy/paste the content of the script in a file in your system, then give it permissions and execute the installer script. This will install Docker, Docker-Compose and DDEV in your Linux system (Ubuntu, Debian). Also it will install some basic resources like git, jq, curl and basic packages.  

```bash
$ chmod +x installing_docker_dockercompose_ddev
$ ./installing_docker_dockercompose_ddev
```
This resource is available inside the folder `/scripts` in the root folder of the project.  


### Installing
```bash
$ git clone https://github.com/davidjguru/summerhouse.git
$ cd summerhouse
$ ddev start
```
And the project will be loaded, configured, enabled and deployed in your local environment. You will see the main URLs opening in your browser.

### Addresses
Summer House will deploy a series of containers in an internal network connected by DDEV, with internal or external addresses (or both), depending on the service they offer to the project.  
- **Drupal backend**
 ```
  http://backend.summerhouse.ddev.site
  https://backend.summerhouse.ddev.site
  http://summerhouse.ddev.site
  https://summerhouse.ddev.site
  http://summerhouse.ddev.site:80
  ddev-summerhouse-web:443 (internal)
```

- **React Frontend**
```
http://react.summerhouse.ddev.site
https://react.summerhouse.ddev.site
http://summerhouse.ddev.site:3000
https://summerhouse.ddev.site:3001 
ddev-summerhouse-frontend_react:3000 (internal)
```
- **Database**
```
ddev-summerhouse-db:3306 (internal)
```

- **MkDocs**
```
http://summerhouse.ddev.site:8091
https://summerhouse.ddev.site:8443
ddev-summerhouse-mkdocs:8000 (internal)
``` 

- **PHPMyAdmin** 
```
http://summerhouse.ddev.site:8036
https://summerhouse.ddev.site:8037
ddev-summerhouse-dba:80 (internal)
```

- **Portainer:** 
```
http://summerhouse.ddev.site:9001
https://summerhouse.ddev.site:8001
ddev-summerhouse-portainer:9000 (internal)
```

- **Mailhog** 
```
http://summerhouse.ddev.site:8025
https://summerhouse.ddev.site:8026
```

### Resources // Services
- web - Drupal backend for editorial task.
- frontend_react - ReactJS-based frontend.
- db - Drupal database.
- mkdocs - Static Site for internal documentation.
- PHPMyAdmin - Graphic Interface for the Drupal database.
- portainer - Graphic Interface for managing Containers in a visual way.
- Mailhog - Email manager for testing. 

### Useful Links 
* See the Issue Queue: [davidjguru/summerhouse/issues](https://github.com/davidjguru/summerhouse/issues)  
* See the Work In Progress: [davidjguru/summerhouse/project](https://github.com/davidjguru/summerhouse/projects/1)  
* See the related Milestones: [davidjguru/summerhouse/milestones](https://github.com/davidjguru/summerhouse/milestones)  
* See the Documentation pages: [davidjguru/summerhouse/wiki](https://github.com/davidjguru/summerhouse/wiki)  