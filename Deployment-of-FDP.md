Here we describe the steps to make a local deployment of a FDP. We mainly follow the official instruction described on https://fairdatapoint.readthedocs.io/en/latest/deployment/local-deployment.html, but we give more details to make sure every one can easily follow the instruction.

1. Before doing a local deployment, make sure docker compose is already installed (https://docs.docker.com/compose/).

2. With that docker compose in place, then could start following the instruction at https://fairdatapoint.readthedocs.io/en/latest/deployment/local-deployment.html

2.1 create a yml file, with the name docker-compose, fill the docker-compose.yml file with the following content

# docker-compose.yml

 version: '3'
 services:

     fdp:
         image: fairdata/fairdatapoint:1.16

     fdp-client:
         image: fairdata/fairdatapoint-client:1.16
         ports:
             - 80:80
         environment:
             - FDP_HOST=fdp

     mongo:
         image: mongo:4.0.12

2.2 at the same folder where this yml file is, run cmd in a cmd line: docker-compose up -d