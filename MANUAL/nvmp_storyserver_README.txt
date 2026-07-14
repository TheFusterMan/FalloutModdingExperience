  88888b.  888  888 88888b.d88b.  88888b.        888  888
  888 "88b 888  888 888 "888 "88b 888 "88b       `Y8bd8P' 
  888  888 Y88  88P 888  888  888 888  888 888888  X88K   
  888  888  Y8bd8P  888  888  888 888 d88P       .d8""8b. 
  888  888   Y88P   888  888  888 88888P"        888  888 
                                  888                     
                                  888                     
                                  888             

   >> CO:OP Server Build <<

   Our Discord  : https://discord.gg/X4Sdjdu7Zs
   Our Patreon  : https://www.patreon.com/newvegasmp

   Setup Page   : https://wiki.nv-mp.com/en/sever-hosting/setting-up-coop

   This is the beta test of the CO:OP server.

   Setup:
     1.  Place NVMP-StoryServer.exe in your main Fallout: New Vegas folder. It must
         be ran alongside your current Fallout installation you want to play with
         other players on.

     2.  Ensure any ESP/ESM mods you are running locally, your friends have too. 
         Any incompatibilities will result in other players being kicked on connection.

     3.  Run NVMP-StoryServer.exe and allow it access to your local network. The server
         should now be running on default port 27015. You can try this out by connecting
         locally in the client launcher using "Connect via IP" and tying "localhost:27015".

     4.  You should connect successfully, if not then you will need to look at the previous 
         steps once again.

     5.  For WAN: other players will need to now connect to your IP address and port if you have
         a correct public port forward setup. If this has not been set up, Google "port
         forwarding" and use port 27015. 

         (alternatively)  NV:MP should work with Hamachi or other LAN based setups.

   Errors:
     "Server is out of date compared to client, consider updating the server"
         You need to update the server binary.

     "Invalid mod revisions"
         The player receiving this message is using invalid mods, they need to make sure they have the 
         exact same mods the server (the main player) is running.