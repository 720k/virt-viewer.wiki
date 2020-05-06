# A more detailed explanation
Before patching virt-viewer and installing a new guest OS service, the hypervisor should know the need of a new
Spice port channel. There are different ways to do this: modifying the VM XML with virsh or creating a hook (hooks in RHEV environment). 
New port look like this (pay attention to port attribute that is sequential to others):
* `<channel type='spiceport'>`
* `<source channel='io.bplayer.data.0'/>`
* `<target type='virtio' name='io.bplayer.data.0'/>`
* `<address type='virtio-serial' controller='0' bus='0' port='3'/>`
* `</channel>`

Patch the spice linux client ‘remote-viewer’; every **io.*** port channel should be redirected to unix socket in temp directory, with process ID as part of the name allowing multiple instances: 
**`/tmp/remote-viewer-4345/io.bplayer.data.0`**
bplayer-backend can connect to this slot for its service. One port, one connection, no multiplexing.

Install/start service inside Windows Guest that forward the port (courtesy of QEMU)
**`\\.\global\io.bplayer.data.0`**
 to user unprivileged space, it eliminates the necessity of admin rights; in Windows local ports are called named pipe so the port should look like:
**`\\.\namedpipe\io.bplayer.data.0`**
Same no multiplexing rule here.
Technically it is possible to change ACL of the original port, giving Users group full access (like COM1) and collaterally avoiding use of dedicated services, less point of failures!
For my test I adapted the, already existing, webdavd service, discovering that GTK3 for Windows doesn’t support local socket.
BPlayer Frontend (Windows) / backend (Linux) are developed with Qt framework.
Frontend is very simple, satisfy media requests (open, seek, read,close) received via conduit and returns data.
Bplayer backend, with libmpv-dev, controls an instance of MPV, register MPV stream protocol and when MPV asks for media, it fowards requests via conduit to front-end, the only one part that can actually touch the media file.