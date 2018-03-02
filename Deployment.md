# Where do we put all our stuff?

Our current resource provider is Digital Ocean, which has droplets that we can scale up at will as well as storage options for files that require saving. The intended architecture of how we will arrange droplets and storage units for scaling should be discussed further but for now, we have a staging application on one droplet that handles basically all tested functionality of the server. These parts can be offloaded and moved with the construction of new Docker Containers when the time comes.

## Deployment Locations

Each service uses HTTPS for security reasons, so remember this when attempting to access a service. We don't allow port 80, so HTTP will not work.

[Staging Application](https://staging.halp.derekwang.net/)

## Proposed Version
We should have a droplet that contains the main gateway which would then point to a different droplet that has scalable storage capability. We most likely don't want all of this in one place. Currently, we are unsure of whether or not Redis will need to move since sessions are kind of a small thing but the database will need to be on its own server.

Separate from the storage will be the file collection, which is probably a different arrangement of droplet + storage.

These three services should all talk to each other, and the separation of data should allow us better ability to scale up as well as facilitate future redundant services.
 