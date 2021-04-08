
This is a proof of concept that good multimedia capabilities can be achieved, in a Virtual Desktop Infrastructure, shifting the decoding power needs from host to client; even cheaper devices like RaspberryPi can decode h264 1080p30 gracefully so, instead of consume hypervisor CPU cycles decoding media  (VM) and encoding media (spice server), let's  data flow to the client and use its decode capabilities.

The idea in this three way guest-host-client scenario is to create a simple way to transfer data between Guest and Client, transparently and without weakening the infrastructure: The [Conduit](https://github.com/720k/virt-viewer/wiki/spice-conduit-d).

A patched virt-viewer and a Guest software service can put in place such channel without tampering server side software or spice protocol, decoupling the functionality from the remote viewer.

A player ([bPlayer](https://github.com/720k/virt-viewer/wiki/bPlayer)) splitted in two parts, frontend and backend, with a simple MPV stream encapsulation protocol will do the rest. 

A more [deeper explanation](https://github.com/720k/virt-viewer/wiki/Unfolding) and a some sparse [thoughts](https://github.com/720k/virt-viewer/wiki/Ideas).






