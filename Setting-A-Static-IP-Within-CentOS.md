# **- JJones Tech Journal: SYS-255-51 | Setting A Static IP Within CentOS -**

Here were my steps for setting up a static IP for CentOS:

After logging in through my default root credentials, I enter the 'nmtui' app through entering its name on the prompt. From there I edit the connection of 'ens192' so that the IPV4 Configuration is set to manual, thus I can begin my modifications. I set the address to '10.0.5.3/24' - Gateway to '10.0.5.2' DNS server to '10.0.5.5' - and lastly I enter my own domain into 'search domains' : 'joshua.jones.local'. I also hit the checkbox to 'automatically connect' under the IPV6 tab.