1. I tested this primarily on Ubuntu.  Installing this seems to get all the dependencies:
```
apt-get install -y make linux-libc-dev pkg-config \
        devscripts libaio-dev libc6-dev gcc meson \
	python3-pyelftools uuid-dev libssl-dev \
	libibverbs-dev libfuse-dev libiscsi-dev \
	zlib1g-dev libfdt-dev libpcap0.8-dev \
	libncurses-dev libcunit1-dev \
	build-essential nasm autoconf libtool automake
```
2. Checkout my version of spdk:
```
git clone https://github.com/keithalucas/spdk
git checkout longhorn
```
3. Configure and make:
```
cd spdk
git submodule update --init
./configure
make
```
4. Run
```
./build/bin/spdk_tgt
```

You can run multiple instances of SPDK on a single host by specifying different socket paths on the command line with `-r`.  The default socket path is `/var/tmp/spdk.sock`.  For example, this starts SPDK with a different socket:
```
./build/bin/spdk_tgt -r /var/tmp/spdk2.sock
``` 
