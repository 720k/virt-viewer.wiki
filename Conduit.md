# About Conduit...
Conduit is just synonym of channel, de facto, it is a Spice port-channel (see Spice protocol [https://www.spice-space.org/documentation.html](https://www.spice-space.org/documentation.html) ) with a reverse dns name that starts with **io.*** .
Virt-viewer redirects this kind of port channel to local socket while a guest OS service does the same inside the virtual machine. 
Both guest and client see conduit as a local port, with unprivileged access, named after the port channel.


 [spice-conduit-d source](https://github.com/720k/spice-conduit-d)
