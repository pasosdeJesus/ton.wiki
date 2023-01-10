
# 1. Compiling the basic tools

The `adJ` branch of this repository started by replicating the changes of the branch adJ of https://github.com/vtamara/newton-blockchain-ton

These instruction are based on https://ton.org/docs/#/compile


OpenBSD/adJ 7.1p1 already has all the required packages for running ton (in particular `libmicrohttpd`).  For compiling install `cmake`, `ninja` and `dwz`.  Then start with the base preparation:

```
git clone https://github.com/pasosdeJesus/ton.git
cd ton
git checkout adJ
git submodule update --init
mkdir ../liteclient-build
cd ../liteclient-build
cmake ../ton`
```

After, you can build each one of the components.  Start with `lite-client` (a client to connect to mainnet or testnet):
```
cmake --build . --target lite-client
```

Try it in testnet by running the following (if you prefer to try mainnet instead replace `testnet-global.config.json` with `global.config.json`):
```
wget https://ton-blockchain.github.io/testnet-global.config.json
./lite-client/lite-client -C testnet-global.config.json
```
It will connect to a validator that can answer commands (see them with help), for example to check the most recent block:
```
last
```
Exit with `quit` or Control-C

Compile the compiler `func` (FunC is a high level language for smart contracts) with:
```
cmake --build . --target func
```

Try it to compile the smart contract of a standard wallet with
```
./crypto/func -o w3.fif -SPA ../ton/crypto/smartcont/stdlib.fc ../ton/crypto/smartcont/wallet3-code.fc
```
It will generate the file `w3.fif` in fift assembler.


Compile the compiler fift (assembler for TVM) with:
```
cmake --build . --target fift
```

To run the fift file as a script (like the one generated with func):
```
export FIFTPATH=../ton/crypto/fift/lib:../ton/crypto/smartcont/
./crypto/fift -s w3.fif 
```

However to generate a boc file (binary representation of a cell) you should edit `w3.fif` and add at the end the line
```
boc>B "w3.cell" B>file
```
By running again 
```
./crypto/fift -s w3.fif 
```

It will generate the binary file `w3.cell` with the smart contract.


# 2. Tests

To compile and run the tests:
```
cmake --build . --target test-ed25519-crypto test-ed25519 test-bigint test-vm test-fift test-cells test-smartcont test-net test-tdactor test-tdutils test-tonlib-offline test-adnl test-dht test-rldp test-rldp2 test-catchain test-fec test-tddb test-db test
```

# 3. Patches in branch adJ of this repository

Initial patches that allowed compilation on adJ were accepted <https://github.com/ton-blockchain/ton/pull/430> and were running in the master branch since beginning of 2023.


# 4. Port of the ton tools for OpenBSD/adJ

Regarding the port of all the ton tools that we maintain at: https://github.com/pasosdeJesus/adJ/tree/main/arboldes/usr/ports/mystuff/net/ton

That port uses the full compilation of cmake that we try only after the patches described in section 2 are working.

Update the Makefile of the port with the right commit presented with git log in the updated branch adJ of this repository.
