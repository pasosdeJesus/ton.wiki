The adJ branch of this repository replicates the changes of the branch adJ of https://github.com/vtamara/newton-blockchain-ton

To compile it in OpenBSD/adJ:

```
git clone https://github.com/pasosdeJesus/ton.git
cd ton
git checkout adJ
git submodule update --init
mkdir ../liteclient-build
cd ../liteclient-build
cmake ../ton
```
