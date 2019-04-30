# Install openfoam docker container.
https://hub.docker.com/r/openfoam/openfoam-dev-graphical-apps official container.
##### Download and start docker,open **cmd** and enter:
`docker pull openfoam/openfoam-dev-graphical-apps `
##### When download will be finish, enter commands:
`docker run -it openfoam/openfoam-dev-graphical-apps /bin/bash/`
#### You entered the container.
##### Enter 2 commands:
##### `cd /opt/openfoam-dev`
##### `ls` 
#### You should see output:
_Allwmake  COPYING  README.org  README_scotch  applications  bin  build-stamp  doc  etc  platforms  src  test  tutorials  wmake_