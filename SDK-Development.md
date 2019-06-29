<h2 align="center">
  <br/>
  <a href='https://raiden.network/'><img 
      width='400px' 
      alt='' 
      src="https://user-images.githubusercontent.com/35398162/54018436-ee3f6300-4188-11e9-9b4e-0666c44cda53.png" /></a>
  <br/>
  Raiden Light Client SDK Development
  <br/>
</h2>

<h4 align="center">
  Architecture description, code style and patterns, tips & tricks, caveats, typing and pits to avoid!
</h4>

The Raiden Light Client SDK is a [Raiden Network](https://raiden.network) compatible client written in **Typescript**, capable of running in modern web3-enabled browsers, wallets and Node.js environments, requiring not much more than a web3 provider like [Metamask](https://metamask.io), [Parity](https://www.parity.io) or [Geth](https://geth.ethereum.org).

The SDK is built in based on some concepts and libraries:
* Functional Programming paradigm
* [redux](https://redux.js.org/) architecture
* strict typing data model aided by [io-ts](https://github.com/gcanti/io-ts) runtime type system
* [rxjs](https://rxjs.dev/) Observable asynchronous tasks through [redux-observable](https://redux-observable.js.org/) Epics
* Off-chain communication performed through a federation of [Matrix.org](https://matrix.org) servers using the [matrix-js-sdk](https://github.com/matrix-org/matrix-js-sdk) library

Below you can find a detailed explanation of the architecture so far, things to keep in mind while writting new functionality or reading the code, as well as a list of issues encountered so far and solutions for them. Feel free to aggregate gg

## Table of Contents
- [Architecture](#architecture)
  * [Vertical Stack](#vertical-stack)
  * [Horizontal Folders structure](#horizontal-folders-structure)
- [Typing system](#typing-system)
  * [Branded types](#branded-types)
- [Epics](#epics)

## Architecture

This part assumes you've seen and understood the [Architecture Overview](/raiden-network/light-client##raiden-light-client-sdk), now we're going to dive into the internal machinery of the SDK. We've mentioned it uses redux, rxjs and epics, but how they compose together? There's 2 perspectives of the architecture: vertical and horizontal.

### [Vertical] Stack

The SDK is written in a functional way, and therefore it uses simple functions and type schemas like interfaces to separate logic and data, instead of classes as the traditional OOP paradigm. The only class and main entry point is the [Raiden](https://github.com/raiden-network/light-client/blob/e3ffb1b24e25ffca1c072a9335b00d47bc148d81/raiden/src/raiden.ts#L66) class, which is usually instantiated through the [`async Raiden.create`](https://github.com/raiden-network/light-client/blob/e3ffb1b24e25ffca1c072a9335b00d47bc148d81/raiden/src/raiden.ts#L231) static method. This factory needs to be async so it can construct the required objects to be passed to the constructor from more common parameters, and then return the constructed `Raiden` client object.

The `Raiden` constructor instantiates and starts a central redux `store`, responsible for handling **actions** which may perform **state changes** on the **reducers**. Right after the reducer, actions also go to the **epics** middleware, which acts as an _actions pipeline_, with **observables** for actions and current state, and may perform synchronous or asynchronous tasks and optionally output new actions, which are then fed back to the store and then the pipeline.

After initialization/instantiation, `Raiden` client instance perform actions exclusively by dispatching [**request**] actions to the `store`, and possibly waiting for the respective **success** or **error** to flow through the action pipeline. The actions are created using [typesafe-actions](https://github.com/piotrwitek/typesafe-actions) action-creators, with the [Flux Standard Action](https://github.com/redux-utilities/flux-standard-action) schema/pattern.

All the business logic happens on the epics. Their 3rd parameter is a **dependencies** object, which acts as a dependency injector (DI), containing everything it needs to interact with the world, from configuration variables to the ethers `Provider` instance. The epics subscription is handled by the middleware, so the epics are simple factories which receives the `action$` and `state$` observables and the dependencies, and output an observable of new actions. They can listen and react to

### [Horizontal] Folders structure

We try to keep the project structure organized in a domain-driven logic. It means each each folder under `src` represents a **semantic** domain, and should as much as possible use and depend on things inside it. This is specially valid for **actions**, **reducers**, **epics**, **state** and specific **functions**.

* [`abi`](https://github.com/raiden-network/light-client/tree/master/raiden/src/abi), [`deployment`](https://github.com/raiden-network/light-client/tree/master/raiden/src/deployment): data directories, don't contain logic; former is the output of [typechain](https://github.com/ethereum-ts/TypeChain) contracts interfaces (for contracts type safety) adn later is information about the known deployed Raiden contracts for the ethereum test networks/
* [`utils`](https://github.com/raiden-network/light-client/tree/master/raiden/src/utils): common functions and types for the whole Light Client. Code here **should not** depend on other SDK modules, but may depend on external, 3rd-party libraries.
* [`store`](https://github.com/raiden-network/light-client/tree/master/raiden/src/store): actions, epics and utils used by Raiden store/state and initialization/shutdown. More generic, light code, which doesn't fit well in the other domains.
* [`channels`](https://github.com/raiden-network/light-client/tree/master/raiden/src/channels): blockchain and channel manager contracts logic. Mostly code to listen for events and perform blockchain actions as opening a channel, detecting a deposit or informing a closed channel became settleable.
* [`transport`](https://github.com/raiden-network/light-client/tree/master/raiden/src/transport): Off-chain transport/communication, mainly matrix code, from initialization and login logic, room creation, invite and maintainance tasks and actually sneding and receiving text messages to other Raiden nodes.
* [`messages`](https://github.com/raiden-network/light-client/tree/master/raiden/src/messages): Messages data models and validation, serialization/deserialization utils.
* [`./` (src)](https://github.com/raiden-network/light-client/tree/master/raiden/src): `Raiden` client and public API, root epic, reducer, action, specific types, constants, etc... anything which should be _global_.

Notice the different domains may contain logic which interacts with other domains, or even has subjectively the same amount of logic interacting with two different modules: e.g. [`matrixMonitorChannelPresenceEpic`](https://github.com/raiden-network/light-client/blob/e3ffb1b24e25ffca1c072a9335b00d47bc148d81/raiden/src/transport/epics.ts#L871) simply outputs an action to tell matrix to monitor the presence for any valid Matrix user for the address of the partner of any detected channel. It could equally be implemented in either `channels` or `transport` modules. In any case, it's developer's responsibility to decide to which module/domain any function, data or type belongs or has more affinity, has most code depending upon or depended of, and put it where it feels more right. These are just suggestions on how to keep a well organized codebase.

## Typing system

One of the main development targets is correctness and TypeScript compile-time checks to aid implementation, validation and integration of the diffent parts of the codebase. `io-ts` is a library which all allows to bridge the gap between TypeScript's compile-time safety and runtime validations. Basically, the problem it solves is: you can tell TypeScript that a function argument, return or a variable is of a given type, and it'll help you not do wrong things with this information (e.g. passing a `number` to a function which expects a `string`) while writting your code; but when you're dealing with unknown data (e.g. a handled state file, a incoming message, etc), you can't be sure it matches your expectations, and if not, very bad things can happen.

`io-ts` solves this by allowing you to create **codecs**: real runtime objects which are able to verify the expectations (e.g. type) of any data, validating it and type guarding your code. They're also able to decode data from some (usually a more primitive) input type to the expected runtime instance/value, as well as encode a value to a given output format. Better yet, each codec have an associated compile-time **type**, to tell TypeScript what the output data of a codec looks like, allowing TypeScript to do its magic without needing to declare twice your data structure (one for runtime validation, other for compile-time type checks).
Finally, codecs can be composed in almost any way supported by TypeScript, making it very powerful. Example:
```typescript
import * as t from 'io-ts';
const Data = t.type({ key: t.number }); // this is the codec, a real object
type Data = t.TypeOf<typeof Data>; // this is the type for the above codec, actually: { key: number; }
const mydata = JSON.parse('{ "key": 123 }'); // mydata type is any
const decoded = Data.decode(mydata); // decoded is Either an error (left) or the expected value (right)
if (decoded.isLeft()) throw decoded.value;
// from now on, decoded.value is known to be of type Data, thus mydata.key is number
const sq: number = Math.pow(decoded.value.key, 2)
```

We can use it to have validate strong guarantees about unsafe data, can define our own codecs to serialize and deserialize custom objects, and as typeguards to narrow broader types to more specific ones.

### Branded types

TypeScript branded types (aka. poor man's nominal typing) helps developers provide hints/refinements about specific types which can be compared to full inheritance systems in OOP paradigms. It consists basically of making a branded type TB as the intersection of base type A with some brand B, which makes the branded type more specific. So, `type TB = number & { brand }` is equivalent in OO of making an inherited/child class `TB` extending `number`. You can still pass `TB` where `number` is expected (and it's a child of number), but you can't pass a simple `number` where `TB` is expected unless you type-cast it.

On TypeScript, all this normally happens only at compile-time (the brand usually is just an interface with a `unique symbol`), having no impact at runtime, when the variable would effectivelly be a simple `number`. `io-ts` allows us to have codecs which also validates if a parent type matches the expectations to be considered a branded/child type, allowing us to also have specific type safety beyond just validating some data is a `string` or not.

For example, in our [types](https://github.com/raiden-network/light-client/tree/master/raiden/src/utils/types.ts), we declare the type `Address`, which is (actually) a `string`, which happens to be validated to also be a `HexString` of size `20 bytes`, and which also happens to be in the checksummed format, without ceasing to be a `string`!

We look to make all the types we use as restrict as needed, specially considering externally-originated data, like messages, as the security of the system may depend on doing the right thing, always.

## Epics

Epics can choose to act on any action or state change, or even dependencies, but it's important they try to follow the UNIX philosophy: do one thing, and do it well. So, as much as possible, each epic should listen a single event type, and output only the potential outcome actions of its specific task.
Be careful to not complete the output observable if the system is still running, or its function will be lost, as subscriptions aren't restarted.
[WIP]