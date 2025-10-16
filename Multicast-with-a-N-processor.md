## Command Line Tasks
* Turn IGMPPROXY ON
* If you need the packets to route beyond the LAN's subnet then use the command MCASTTTL 10/20/30/whatever is appropriate.

## C# Tasks

* Use Crestron's UDP server like I do in https://github.com/AV-Coders/crestron-components/blob/main/CommunicationClients/CrestronMulticastClient.cs
* Set up Port forwards for the multicast IP and port on the Router: eg: CrestronEthernetHelper.AddPortForwarding(port, port, MulticastAddress, CrestronEthernetHelper.ePortMapTransport.UDP);

This will get traffic from the LAN subnet into your code, and it will let you multicast route.  Getting packets from other subnets is still unclear.