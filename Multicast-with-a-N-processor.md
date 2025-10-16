Currently I have it mostly working, the only issue is that packets from other VLANs aren't making it past the router.

## Command Line Tasks
* Turn IGMPPROXY ON
* If you need the outgoing packets to route beyond the LAN, then use the command MCASTTTL 10/20/30/whatever is appropriate.

## C# Tasks
* Use Crestron's UDP server like I do in https://github.com/AV-Coders/crestron-components/blob/main/CommunicationClients/CrestronMulticastClient.cs
* Set up Port forwards for the multicast IP and port on the Router: 
> CrestronEthernetHelper.AddPortForwarding(port, port, MulticastAddress, CrestronEthernetHelper.ePortMapTransport.UDP);

This gets bidirectional multicast working within the LAN only.  Getting packets from other subnets is still unclear, MCASTTTL will let your outgoing packets route if required.