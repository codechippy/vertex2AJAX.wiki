HD Fury Vertex 2 has an infra red and an IP API that let you control it as standard.
I wanted to be able to automate some actions via its web interface instead.
Then I use Homeassistant REST command to automate actions

I accepts GET commands via ajax.
Here are the list of commands that I have made use of

trigger the test screen generator
http://your ip address of vertex 2/cmd?siggen=4k60%20bar%20none   returns OK
turn off the screeb generator
http://your ip adddress of vertex 2/cmd?siggen=off                returns OK


Homeassistant config.yaml entry

rest_command:
  siggen_on:
    url: "http://192.168.86.35/cmd?siggen=4k60%20bar%20none"
    method: get
  siggen_off:
    url: "http://192.168.86.35/cmd?siggen=off"
    method: get

We can than add siggen_on and siggen_off  as an action in a Homeassistant automation.


