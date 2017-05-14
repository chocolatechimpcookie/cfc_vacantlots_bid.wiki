## Motivation
We want to minimize the risk of our code working in one development environment but not on the production server. One way we can avoid that is to actually do development on a server that is configured to be the same as the production server. We can access the webpage we are working on through a SSH tunnel and view it on a browser on our local machine.

## Setting environment on the remote server
SSH onto the remote server. (Everything is assumed to be on the remote server unless specified) :
```bash
local-machine$ ssh username@hostname
```
On the remote server, clone our github repository:
```bash
$ git clone https://github.com/chocolatechimpcookie/cfc_vacantlots_bid.git
```
### Setup nvm. 
This is following the [instructions on digital ocean](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04). All the packages requiring sudo should already be installed (if not contact the admin). First download the install script:
```bash
$ curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh
```
They recommend inspecting the installation script with nano:
```bash
$ nano install_nvm.sh
```
Then run the install script
```bash
bash install_nvm.sh
```
And restart your terminal or source your profile.

Then install the correct version:
```bash
nvm install v7.7.2
```
## Run the server
The mongodb server is already running. You just have to start the node server in the directory where
you cloned the repository:
```bash
$ node server.js
```

## Setup SSH tunnel
(I am following a [blog post](https://coderwall.com/p/ohk6cg/remote-access-to-ipython-notebooks-via-ssh) for how to connect to ipython notebooks running on a remote machine)
```bash
local-machine$ ssh -N -L localhost:8888:localhost:3000 username@hostname
```
## Test the website!
Open a web browser on the local machine and go to `localhost:8888`. If everything worked you should see the website load up from the remote server.
