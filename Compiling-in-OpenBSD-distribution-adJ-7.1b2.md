The adJ branch of this repository replicates the changes of the branch adJ of https://github.com/vtamara/newton-blockchain-ton

These instruction are based on https://ton.org/docs/#/compile

OpenBSD/adJ 7.1b2 already has all the required packages for running ton (in particular `libmicrohttpd`).  For compiling install `cmake`, `ninja` and `dwz`.

To compile it in OpenBSD/adJ 7.1b2:

Start with the base preparation:

```
git clone https://github.com/pasosdeJesus/ton.git
cd ton
git checkout adJ
git submodule update --init
mkdir ../liteclient-build
cd ../liteclient-build
cmake ../ton`
```

After you can build one of the components, let's say `lite-client`
```
cmake --build . --target lite-client
```

Try it in main-net by running:

```
wget https://ton-blockchain.github.io/global.config.json
./lite-client/lite-client -C global.config.json
```
It will connect to a server that can answer commands (see them with help), for example to check the most recent block:
```
last
```