Ask-Your-Repository deploys it services in docker containers that are orchestrated on the server. Thus, Jona is dockerized for production. 

## Dockerfile
The Dockerfile contains the build instructions for the Jona image. 
First it executes `yarn build` to make a production build of the react Javascript code (refer to the docs for more information about building react for production). In the second step the content of the resulting build folder is served statically with nginx. This is also called a two-phase Docker build.

You can build the Jona image on your computer running `docker build .` in der directory where the Dockerfile is located.

You need none of this for development. Use the command `yarn start` to start the react server locally and enjoy developing. 