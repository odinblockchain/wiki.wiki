Provision an instance, we recommend Ubuntu 16.04 LTS (Sept 2018)

### DigitalOcean
* Setup an [SSH key](https://cloud.digitalocean.com/account/security)
* [Create](https://cloud.digitalocean.com/droplets/new) -> Droplets
* Distributions, Ubuntu 16.04 x64
* Select region and ensure an SSH key is added to the created instance.

SSH to root@your.droplet.ip and run the following on the command line
```
apt-get update
apt-get dist-upgrade -y
apt-get install -y build-essential software-properties-common libtool \
	autotools-dev pkg-config libssl-dev libboost-all-dev \
	libminiupnpc-dev autoconf automake libevent-dev git
add-apt-repository -y ppa:bitcoin/bitcoin \
	&& apt-get update \
	&& apt-get install -y libdb4.8-dev libdb4.8++-dev
git clone https://github.com/Manbearpixel/Odin.git \
	&& cd Odin \
	&& git checkout odin-fork \
	&& ./autogen.sh \
	&& ./configure \
	&& make \
	&& make install
```
