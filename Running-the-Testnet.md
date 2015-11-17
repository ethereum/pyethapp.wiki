### Prerequisites

This guide assumes that you already installed the pyethapp, if not see the [Getting Started](https://github.com/ethereum/pyethapp/wiki/Getting-Started) Page.

### Introduction 

Using a testnet, allows users to access a network w/o having to have real Ethers. It is therefore also practical to use for contract-testing/developing purposes. Lastly the main advantage the testnet has over it's own private chain, is that one does not have to mine to get transactions and contracts on the chain. Usually there are already a few nodes in the network doing this for you w/o having hefty mining power. So you still can start mining and will get some Ether every now and then even on a mortal machine.

### Getting started

To access the testnet, called Morden, use the option `--profile morden`. Additionally you need to specify a data directory in which you want to store the state of the Morden testnet using the option `--datadir '../pyethapp/state'`. Where 'state' is the newly created state folder for the Morden testnet.

An example call would look like this:

`pyethapp --profile morden --data-dir '/home/user/Ethereum/pyethapp/state' run`

After you did that you will automatically sync with the testnet. This step takes some time, so go ahead and grab some coffee.

### Accounts, Transactions, Contracts

+ For creating, unlocking Accounts, as well as how to get some free Ether (on the testnet) see [here](https://github.com/ethereum/pyethapp/wiki/Account-Management).

+ For how to send transactions and creating contracts see [here](https://github.com/ethereum/pyethapp/wiki/The_Console)

### Example Application using web3.js

Let's implement an interface for the namereg-contract seen [here](https://github.com/ethereum/pyethapp/wiki/The_Console).

What we want to do in this example is to interact with our namereg-contract on the Blockchain via a html-file using some browser. So the challenge becomes, how to close the bridge between this html-file and the full node, for example the pyethapp node on our local machine.

What we need to do is to open our node to potential listeners by opening a JSON-RPC endpoint. Each client has a different default [endpoint](https://github.com/ethereum/wiki/wiki/JSON-RPC#json-rpc-endpoint) and different [options](https://github.com/ethereum/wiki/wiki/JSON-RPC#go) to open them. The Python client opens this endpoint by [default](https://github.com/ethereum/wiki/wiki/JSON-RPC#python).

On the other side, we need to specify in our html-file how it could become such a listener. This is most commonly done using the Ethereum compatible JavaScript API - [web3.js](https://github.com/ethereum/web3.js/tree/master).

### Example Application using JSON-RPC