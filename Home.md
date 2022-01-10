`ｐｒｏｊｅｃｔ　🪄`
The goal of this project is to give everybody instant access to DNS services while eliminating as much dependence on existing infrastructure as possible.

# What is a SwagTag?

A SwagTag is a domain name service that uses decentralized, traditional and distributed networks together to provide public name services that are more easy to use, useful, and more cost-effective than traditional alternatives. 

these SwagTag names currently have 3 modes of configuration:
 - A records will statically resolve to the IP address you assign to it
 - ddns records use swarm technology to resolve to your IP address dynamically
 - tun records will redirect to a web relay server which makes a swarm tunnel to your host, for people who need to access hosts behind firewalls

When you register a SwagTag e.g. ```myname```, you will immediately have a subdomain called myname on all available SwagTag servers
 e.g. ```myname.pointofentry.ga``` will resolve to your server.

When you point your domain to any SwagTag nameserver, it will immediately become a SwagTag nameserver domain, and it will resolve all of the names that the system provides.

When you run the SwagTag nameserver, it is capable of providing any name on the system to any domain pointed to your nameserver, you would typically configure it to point to public SwagTag tunnel which provides the ssl/http relaying for any name configured using a tun record.

When you run the relay server, it can resolve a tunnel connection for any nameserver that is configured to use it.

All of the software for the network, are open source and can be run by anybody, this reinforces the network with more nameservers and domains.