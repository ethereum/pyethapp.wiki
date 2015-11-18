### Prerequisites

This guide assumes that you already installed the pyethapp, if not see the [Getting Started](https://github.com/ethereum/pyethapp/wiki/Getting-Started) Page.

### Introduction 

Using a testnet, allows users to access a network w/o having to have real Ethers. It is therefore practical to use for contract-testing/developing purposes. Compared to its own private chain, the main advantage the testnet has, is that one does not have to mine to get transactions and contracts on the chain. Usually there are already a few nodes in the network doing this for you w/o having hefty mining power. So you still can start mining and will get some Ether every now and then even on a mortal machine.

### Getting started

To access the testnet, called morden network, use the option `--profile morden`.
Additionally one has to set the state data directory. Where the state is the underlying blockchain/database of the network in use. Hence the live network will have a different state than the testnet.
Create a new folder to store the state of the morden network and specifiy the data directory to this folder using the option `--datadir '../pyethapp/state'`. Where 'state' is the newly created state folder for the morden network. 

An example call would look like this:

`pyethapp --profile morden --data-dir '/home/user/Ethereum/pyethapp/state' run`

After you did that you will automatically sync with the testnet. This step takes some time, so go ahead and grab some coffee.

### Accounts, Transactions, Contracts

+ For creating, unlocking Accounts, as well as how to get some free Ether (on the testnet) see [here](https://github.com/ethereum/pyethapp/wiki/Account-Management).

+ For how to send transactions and creating contracts see [here](https://github.com/ethereum/pyethapp/wiki/The_Console)

### Example Application using web3.js

Having the advantages of a testnet in place, it only makes sense to start developing and deploying contracts on it.

So let's implement an interface for the namereg-contract seen [here](https://github.com/ethereum/pyethapp/wiki/The_Console#creating-contracts).

What we want to do in this example is to interact with our namereg-contract on the Blockchain via a HTML file using some browser. So the challenge becomes, how to close the bridge between this HTML file and the full node, for example the pyethapp node on our local machine.

What we need to do is to open our node to potential listeners by opening a JSON-RPC endpoint. Each client-node has a different default [endpoint](https://github.com/ethereum/wiki/wiki/JSON-RPC#json-rpc-endpoint) and different [options](https://github.com/ethereum/wiki/wiki/JSON-RPC#go) to open them. The Python client opens this endpoint by [default](https://github.com/ethereum/wiki/wiki/JSON-RPC#python).

On the other side, we need to specify in our HTML file how it could become such a listener. This is (most ordinary) done using the Ethereum compatible JavaScript API - [web3.js](https://github.com/ethereum/web3.js/tree/master).

```
> mkdir NameRegEx
> cd NameRegEX
> npm install web3
> cd web3
```
How to use web3.js see [here](https://github.com/ethereum/web3.js/tree/master#usage). Where you need to change the port to the default Python endpoint, i.e. 4000. Your JS part in your HTML file should look somewhat similar to this:
```
<script type="text/javascript" src="../dist/web3.js"></script>
<script type="text/javascript">

    var Web3 = require('web3');
    var web3 = new Web3();
    web3.setProvider(new web3.providers.HttpProvider("http://localhost:4000"));

</script>
```
See [here](https://github.com/ethereum/web3.js/tree/master/example) for more examples.

Open a Python client using the '-c jsonrpc.corsdomain="http://localhost:8000"' option.

Create HTML file 



### Example Application using JSON-RPC