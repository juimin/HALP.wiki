# Architecture

Overview of the system's current architecture

## Server Architecture

Main Language: GoLang v1.8
Hosting: Digital Ocean
Storage: Digital Ocean

Server to Database:

We probably want a droplet to handle the gateway. This should connect to a different droplet that we can scale vertically using only storage ([Digital Ocean Block Storage (https://www.digitalocean.com/products/droplets/#DropletsScaleSection)).

Future Scale up:
- Database droplets might need replication for redundancy/availability.
- Compute Droplets may need scale up horiziontally or vertically depnding on the computer capabilities of the application

## Application Architecture

- Under Construction