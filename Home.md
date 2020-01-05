Welcome to the docker-minecraftserver wiki!

## Overview
This Docker image will run a PaperMC server with stock settings and persistent data storage.  This project was used to self-teach Docker - so it may not be properly optimised.

## User Story
As a sysadmin and keen gamer, I want the ability to quickly deploy a PaperMC Minecraft server with the following requirements:
* The game data should be saved to disk
* All game configuration should remain default
* Server console access should be available
* Java RAM settings should be changable
* PaperMC version must be changeable without sacraficing game data
* The Docker image should be subject to automated end-to-end tests.