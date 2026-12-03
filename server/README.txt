FERRO SERVER LIST
=================
A small program that keeps the list of Ferro servers. Run it on one machine that is always on
and that everybody can reach. It is not the game and it does not host a world.

Linux:    chmod +x FerroList-linux && ./FerroList-linux
Windows:  rename FerroList.ex_ to FerroList.exe and run it

It listens on TCP port 27502 (give another port as its only argument to change it). Open that
port in the machine's firewall. Then in Ferro put the machine's address in SERVER LIST ADDRESS
on the HOST and JOIN screens.

A game server only goes on the list if the list machine can reach it on port 27500, so hosts
still have to forward that port. Servers drop off the list about a minute and a half after they
stop.
