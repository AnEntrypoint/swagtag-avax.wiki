# No problem!

You can get servers for free these days! head over to https://oracle.com and register your account

They require a debit card for your identity but they don't charge you anything for three free servers!

You will provide them with a username and an cloud account name, don't lose your cloud account name, losing it makes it very hard to log in.

Once you're logged in to oracle, you will want to click on compute -> instances

Select a compartment, it might ask you to create one, and then create your instances at will.

Here's what you want to check while you're doing your server configuration
 - You should consider naming the machine, if you're hosting swagtag services and relay services, name the one `dns` and the one `relay`
 - You want to be organized regarding your SSH keys, those can be generated at the bottom of the screen. You need to keep the keys organized, out of other peoples hands, and backed up. If you lose the keys you'll have to delete and reload your servers to get access. Use `PuttyGEN` to make keys in windows.
 - You want to select the operating system, we use Ubuntu 20
 - If its an ARM machine, you want to select its specs before saving

After creation, you want to configure its incoming connections by clicking on its instance, then scrolling down, clicking attached VNICS, then the public subnet, then the default security list, you can pass port 53 UDP for incoming if you're running the nameserver, or if you'd prefer a server than can accept all connections, you configure the top rule to allow all incoming and all outgoing connections on all protocols.

You are allowed to create 3 servers for free... their specs look like this:
2x x86 servers:
1gb ram
2 core processor
60gb+ HDD

AND

ARM servers
maximum 24gb ram
max 4 core processor

Our strategy at An🎙️Entrypoint, is running the nameserver on one machine and the relay on another, to avoid relay traffic from interfering with DNS traffic, you can also run them on the same host 😁.

# I have servers, now what do I do?

The first thing you probably want to do is point a swagtag to your server, to make it easy to find and log in to!, you can do this by logging in to the swagtag dashboard and setting the IP address of the server to the IP address you can see in the oracle instance display

# So I can access it through putty terminal, what else can I do?

If you're using the server for experimentation, you can set up a development environment to play in, its recommended to close this before permanently hosting production services, but its a nice way to get the show on the road!

You can get your server running software easily by first setting up docker and acme-companion, this will set up an http host on your machine that can automatically resolve multiple swagtags, and do your SSL.

```
sudo apt update
sudo apt install docker.io -y

echo 'sudo docker run -d --name nginx-proxy -p 80:80 -p 443:443 -v certs:/etc/nginx/certs -v vhost:/etc/nginx/vhost.d -v html:/usr/share/nginx/html -v /var/run/docker.sock:/tmp/docker.sock:ro --restart unless-stopped nginxproxy/nginx-proxy' > startacme.sh

echo 'sudo docker run -d --name nginx-proxy-acme --volumes-from nginx-proxy --volume /var/run/docker.sock:/var/run/docker.sock:ro --volume acme:/etc/acme.sh --env "DEFAULT_EMAIL=$1" --restart unless-stopped nginxproxy/acme-companion' >> startacme.sh

echo 'docker run --detach  --name $1  --env "VIRTUAL_HOST=$2" -e "VIRTUAL_PORT=80" -e "LETSENCRYPT_HOST=$2" /home/ubuntu:/usr/share/nginx/html:ro --restart unless-stopped nginx' > startnginx.sh

echo 'sudo docker run -d --name $1 -e "VIRTUAL_HOST=$2" -e "VIRTUAL_PORT=8443" -e "LETSENCRYPT_HOST=$2" -e PUID=1000 -e PGID=1000 -e PASSWORD=$3 -e SUDO_PASSWORD=$4 -v /home/ubuntu:/config/workspace --restart unless-stopped ghcr.io/linuxserver/code-server' > startcode.sh

chmod +x startacme.sh
chmod +x startnginx.sh
chmod +x startcode.sh
```
## BEFORE RUNNING THIS PART, REPLACE mail@youremail.com with your email address for letsencrypt to read
## replace the word swagtag with your swagtags name, and swagtag.avax.ga to your swagtags domain name
## testnet is yourname.fujiavax.ga and mainnet is yourname.avax.ga
```
startacme.sh mail@youremail.com
startnginx.sh swagtag swagtag.avax.ga
```

Once it is set up you can add any software by putting it in docker containers, your server can host many swagtags!

One such example is VSCODE development container to the server, it's a great way to develop blockchain stuff without having to run anything on your local computer, you can immediately start programming stuff on it, and gives you a persistent terminal to work in

```
startcode.sh code code.swagtag.avax.ga yourpassword yoursudopassword
```

That will set up the command that you use to spawn VSCODE, you want to run it next, specifying your swagtag, login, password and sudo password e.g.

## BEFORE RUNNING THIS PART, REPLACE loginpassword with your preferred password, and sudo password for the password the internal
## user will use to run sudo

```
sh start.sh myname loginpassword sudopassword
```

Your servers workspace will be located in your home directory e.g. /home/ubuntu/

Once run, the above command should resolve myname via letsencrypt and set up vscode for you to log in to, you can visit it by visiting your swagtag! 😎
