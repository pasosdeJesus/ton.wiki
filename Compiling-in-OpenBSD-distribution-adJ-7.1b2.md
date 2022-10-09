The `adJ` branch of this repository started by replicating the changes of the branch adJ of https://github.com/vtamara/newton-blockchain-ton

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

After you can build each one of the components.  Start with `lite-client` (light client to connect to mainnet of testnet):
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
Exit que quit or Control-C


Compile the compiler func (high level language for smart contracts) with:
```
cmake --build . --target func
```

Try it to compile the smart contract of a standard wallet with
```
./crypto/func -o w3.fif -SPA ../ton/crypto/smartcont/stdlib.fc ../ton/crypto/smartcont/wallet3-code.fc
```

Compile the compiler fift (assembler for TVM) with:
```
cmake --build . --target fift
```

Try it to generate binary code from the w3.fif code of the previoous example with:
```
export FIFTPATH=../ton/crypto/fift/lib:../ton/crypto/smartcont/
./crypto/fift fift -s w3.fif 
```