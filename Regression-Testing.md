# Client side:

Take a few command line parameters (how many clients, how many files, etc.) fork some children, create a bunch of random files, use Yars::Client to PUT them to a Yars, GET them from Yars, PUT while GETting, DELETE, etc.

Finish by DELETEing everything you put in (and verifying) so there is nothing left behind.

Capture some basic metrics (ala siege: https://www.joedog.org/siege-home/)

# Server side:

1. Down a disk, shove some files that should end up there, then GET them to see that they ended up somewhere else.

2. Down a server, same thing

3. Inventory the servers/disks, randomly shuffle the bucket map, run balance on all the servers, then re-inventory to verify

