# Using the Light Client in different network setups

## Table of Contents
- [Light Client SDK and Red Eyes](#light-client-sdk-and-red-eyes)
- [The Red Eyes Development Environment](#the-red-eyes-development-environment)
- [Setting up the Red Eyes Development Environment](#setting-up-the-red-eyes-development-environment)
  * [Locating the Development Contracts](#locating-the-development-contracts)
  * [Starting the SDK](#starting-the-sdk)
- [Using the SDK on a Private Chain](#using-the-SDK-on-a-private-chain)

## Light Client SDK and Red Eyes

The Raiden Light Client SDK supports the [Red Eyes] release of Raiden.

In order to be able to accept payments from the Light Client SDK a user needs to run a Red Eyes compatible release on one of the supported testnets, using the production environment. 

You can read more about the limitations of the Red Eyes release in the [release announcement](https://medium.com/raiden-network/red-eyes-mainnet-release-announcement-d48235bbef3c).

## The Red Eyes Development Environment
To avoid the Red Eyes limitations you could use the Red Eyes development environment. Unfortunately the development environment is not supported out of the box and thus some manual setup is required.

> Note! Raiden has included some breaking protocol changes in the latest versions making interoperability between Red Eyes and the latest releases impossible.

## Setting up the Red Eyes Development Environment

### Locating the Development Contracts

The Red Eyes development environment uses `v0.3._` of the Raiden smartcontracts, also known as `pre limits`.

You need to go to the [tagged version](https://github.com/raiden-network/raiden-contracts/tree/fac73623d5b92b7c070fdde2b446648ec9117474/raiden_contracts/data_pre_limits) of the smart contracts and get the deployment information for the test network you want to use.

There are unlimited contracts deployed on Kovan, Rinkeby and Ropsten.

After locating the `deployment_[...].json` file for the network you are interested in you need to copy the deployment json to your projects source directory. You will need to import and use the deployment information during the initialization of the SDK. 

Assume that you have a structure where at the root of your project you have a directory named `src`. In this directory create subdirectory called `deployment` and inside copy the `deployment_[...].json`.

Let's say that you want to use the development environment on Rinkeby. you should have a structure that looks like `src/deployment/deployment_rinkeby.json`.

Next you need to initialize the SDK using the the deployment data from the JSON file you copied in your project.

### Starting the SDK

In your intialization logic you need to import the deployment json.

```typescript=
import rinkebyDeploy from './deployment/deployment_rinkeby.json';
```

After importing the deployment info you need to pass the `contracts` property of the imported json to the SDK factory:

```typescript=

async function initialization() {
    const contracts = (rinkebyDeploy.contracts as unknown) as ContractsInfo;

    const raiden = await Raiden.create(
        provider,
        0,
        window.localStorage,
        contracts
    );
}

```

After completing this step you should be able to use the SDK to manage channels and send payments in the development environment, using the token of your choice.

## Using the SDK on a Private Chain

It is possible to use the SDK on a private network setup. 

There is a pretty detailed guide on how to deploy and run Raiden on a private chain [here](https://raiden-network.readthedocs.io/en/stable/private_net_tutorial.html).

Please keep in mind that for the SDK to be compatible you need either the version `0.4.0` or `0.3._` of the smart contracts deployed on your private chain.

When following the guide above you need to specify `VERSION=0.4.0` or `VERSION=0.3._` as the version of the smart contracts. These versions are for the production and development environment respectively.

In order to deploy the Red Eyes smart contracts you need to call the deploy function like this:

```bash=
python -m raiden_contracts.deploy raiden --rpc-provider $PROVIDER --private-key $PRIV_KEY --gas-price 10 --gas-limit 6000000 --contracts-version $VERSION
```

The deploy script will deploy and verify the deployed contracts. You should be able to see the following in the deploy script's output:

```bash=
Deployment information for chain id = ...  has been updated at .../raiden_contracts/data_0.4.0/deployment_private_net.json.
```

To start the SDK for your private chain setup you need to copy the `deployment_private_net.json` above to your `src/deployment/` directory and then follow the instructions to [start the SDK](#Starting-the-SDK) using the private net deployment information instead.

[Red Eyes]: https://github.com/raiden-network/raiden/releases/tag/v0.100.1
