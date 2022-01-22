* visit www.avax.ga or www.fuji.avax.ga
* register a swagtag

fork https://github.com/ethereum-boilerplate/ethereum-boilerplate.git

* clone out your forked repository

git clone https://github.com/example/ethereum-boilerplate.git

* replace example with your username
cd ethereum-boilerplate

* edit package.json

change "name" to your project nam
change "build" under scripts:
    "build": "react-scripts build && echo example.avax.ga > ./build/CNAME",

replacing example with your swagtag name

* return to swagtag website 
https://www.avax.ga/dashboard.html/#nft
https://www.fuji.avax.ga/dashboard.html/#nft)


* edit your swagtag
fill in name
fill in description
fill in image
fill in social links

select cname

cname is example.github.io (replace example with your github username or organisation name)

ip1 is 185.199.108.153
ip2 is 185.199.109.153
ip3 is 185.199.110.153
ip4 is 185.199.111.153

run yarn build
run yarn deploypage