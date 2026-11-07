After setting up the RTS with the theodolite client Raspberry Pi, you can use a web interface to configure which prism is being tracked.
This is needed for two reasons:
1. Because different prisms have different offsets, which need to be taken into account
2. Because active prisms have different IDs and the RTS needs to know which one to track.
The web interface also allows to start/stop local logging, as well as to restart the theodolite client service, which communicates with the Trimble RTS.

To access the interface, connect to the rpi's wifi and open `http://10.42.0.1:5000`.

<img width="786" height="1712" alt="image" src="https://github.com/user-attachments/assets/08fdfd54-1931-44d1-b5ab-8b4c683cde05" />
