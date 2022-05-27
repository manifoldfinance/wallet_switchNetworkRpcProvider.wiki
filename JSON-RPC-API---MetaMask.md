
# RPC API | MetaMask Docs

> Developer documentation for the MetaMask Ethereum wallet


MetaMask uses the [`ethereum.request(args)` method](https://docs.metamask.io/guide/ethereum-provider.html#ethereum-request-args) to wrap an RPC API.

The API is based on an interface exposed by all Ethereum clients, along with a growing number of methods that may or may not be supported by other wallets.

Tip

All RPC method requests can return errors. Make sure to handle errors for every call to `ethereum.request(args)`.

## [#](https://docs.metamask.io/guide/rpc-api.html#table-of-contents) Table of Contents

-   [Table of Contents](https://docs.metamask.io/guide/rpc-api.html#table-of-contents)
-   [Ethereum JSON-RPC Methods](https://docs.metamask.io/guide/rpc-api.html#ethereum-json-rpc-methods)
-   [Restricted Methods](https://docs.metamask.io/guide/rpc-api.html#restricted-methods)
    -   [eth\_requestAccounts](https://docs.metamask.io/guide/rpc-api.html#eth-requestaccounts)
    -   [wallet\_getPermissions](https://docs.metamask.io/guide/rpc-api.html#wallet-getpermissions)
    -   [wallet\_requestPermissions](https://docs.metamask.io/guide/rpc-api.html#wallet-requestpermissions)
-   [Unrestricted Methods](https://docs.metamask.io/guide/rpc-api.html#unrestricted-methods)
    -   [eth\_decrypt](https://docs.metamask.io/guide/rpc-api.html#eth-decrypt)
    -   [eth\_getEncryptionPublicKey](https://docs.metamask.io/guide/rpc-api.html#eth-getencryptionpublickey)
    -   [wallet\_addEthereumChain](https://docs.metamask.io/guide/rpc-api.html#wallet-addethereumchain)
    -   [wallet\_switchEthereumChain](https://docs.metamask.io/guide/rpc-api.html#wallet-switchethereumchain)
    -   [wallet\_registerOnboarding](https://docs.metamask.io/guide/rpc-api.html#wallet-registeronboarding)
    -   [wallet\_watchAsset](https://docs.metamask.io/guide/rpc-api.html#wallet-watchasset)
-   [Mobile Specific RPC Methods](https://docs.metamask.io/guide/rpc-api.html#mobile-specific-rpc-methods)
    -   [wallet\_scanQRCode](https://docs.metamask.io/guide/rpc-api.html#wallet-scanqrcode)

## [#](https://docs.metamask.io/guide/rpc-api.html#ethereum-json-rpc-methods) Ethereum JSON-RPC Methods

For the Ethereum JSON-RPC API, please see [the Ethereum wiki (opens new window)](https://eth.wiki/json-rpc/API#json-rpc-methods).

Important methods from this API include:

-   [`eth_accounts` (opens new window)](https://eth.wiki/json-rpc/API#eth_accounts)
-   [`eth_call` (opens new window)](https://eth.wiki/json-rpc/API#eth_call)
-   [`eth_getBalance` (opens new window)](https://eth.wiki/json-rpc/API#eth_getbalance)
-   [`eth_sendTransaction` (opens new window)](https://eth.wiki/json-rpc/API#eth_sendtransaction)
-   [`eth_sign` (opens new window)](https://eth.wiki/json-rpc/API#eth_sign)

## [#](https://docs.metamask.io/guide/rpc-api.html#restricted-methods) Restricted Methods

MetaMask introduced Web3 Wallet Permissions via [EIP-2255 (opens new window)](https://eips.ethereum.org/EIPS/eip-2255). In this permissions system, each RPC method is either _restricted_ or _unrestricted_. If a method is restricted, the caller must have the corresponding permission in order to call it. Unrestricted methods, meanwhile, have no corresponding permission. Some of them still rely upon permissions to succeed though (e.g. the signing methods require that you have the `eth_accounts` permission for the signer account), and some require confirmation by the user (e.g. `wallet_addEthereumChain`).

With the exception of [MetaMask Flask (opens new window)](https://metamask.io/flask), the only existing permission is `eth_accounts`, which allows you to access the user's Ethereum address(es). More permissions will be added in the future.

Under the hood, permissions are plain, JSON-compatible objects, with a number of fields that are mostly used internally by MetaMask. The following interface lists the fields that may be of interest to consumers:

If you're interested in learning more about the theory behind this _capability_\-inspired permissions system, we encourage you to take a look at [EIP-2255 (opens new window)](https://eips.ethereum.org/EIPS/eip-2255).

### [#](https://docs.metamask.io/guide/rpc-api.html#eth-requestaccounts) `eth_requestAccounts`

EIP-1102

This method is specified by [EIP-1102 (opens new window)](https://eips.ethereum.org/EIPS/eip-1102). It is equivalent to the deprecated [`ethereum.enable()`](https://docs.metamask.io/guide/ethereum-provider.html#ethereum-enable) provider API method.

Under the hood, it calls [`wallet_requestPermissions`](https://docs.metamask.io/guide/rpc-api.html#wallet-requestpermissions) for the `eth_accounts` permission. Since `eth_accounts` is currently the only permission, this method is all you need for now.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns) Returns

`string[]` - An array of a single, hexadecimal Ethereum address string.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description) Description

Requests that the user provides an Ethereum address to be identified by. Returns a Promise that resolves to an array of a single Ethereum address string. If the user denies the request, the Promise will reject with a `4001` error.

The request causes a MetaMask popup to appear. You should only request the user's accounts in response to user action, such as a button click. You should always disable the button that caused the request to be dispatched, while the request is still pending.

If you can't retrieve the user's account(s), you should encourage the user to initiate an account request.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example) Example

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-getpermissions) `wallet_getPermissions`

Platform Availability

This RPC method is not yet available in MetaMask Mobile.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-2) Returns

`Web3WalletPermission[]` - An array of the caller's permissions.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-2) Description

Gets the caller's current permissions. Returns a Promise that resolves to an array of `Web3WalletPermission` objects. If the caller has no permissions, the array will be empty.

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-requestpermissions) `wallet_requestPermissions`

Platform Availability

This RPC method is not yet available in MetaMask Mobile.

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters) Parameters

-   `Array`
    
    0.  `RequestedPermissions` - The requested permissions.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-3) Returns

`Web3WalletPermission[]` - An array of the caller's permissions.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-3) Description

Requests the given permissions from the user. Returns a Promise that resolves to a non-empty array of `Web3WalletPermission` objects, corresponding to the caller's current permissions. If the user denies the request, the Promise will reject with a `4001` error.

The request causes a MetaMask popup to appear. You should only request permissions in response to user action, such as a button click.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example-2) Example

## [#](https://docs.metamask.io/guide/rpc-api.html#unrestricted-methods) Unrestricted Methods

### [#](https://docs.metamask.io/guide/rpc-api.html#eth-decrypt) `eth_decrypt`

Platform Availability

This RPC method is not yet available in MetaMask Mobile.

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-2) Parameters

-   `Array`
    
    0.  `string` - An encrypted message.
    1.  `string` - The address of the Ethereum account that can decrypt the message.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-4) Returns

`string` - The decrypted message.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-4) Description

Requests that MetaMask decrypts the given encrypted message. The message must have been encrypted using the public encryption key of the given Ethereum address. Returns a Promise that resolves to the decrypted message, or rejects if the decryption attempt fails.

See [`eth_getEncryptionPublicKey`](https://docs.metamask.io/guide/rpc-api.html#eth-getencryptionpublickey) for more information.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example-3) Example

### [#](https://docs.metamask.io/guide/rpc-api.html#eth-getencryptionpublickey) `eth_getEncryptionPublicKey`

Platform Availability

This RPC method is not yet available in MetaMask Mobile.

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-3) Parameters

-   `Array`
    
    0.  `string` - The address of the Ethereum account whose encryption key should be retrieved.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-5) Returns

`string` - The public encryption key of the specified Ethereum account.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-5) Description

Requests that the user shares their public encryption key. Returns a Promise that resolve to the public encryption key, or rejects if the user denied the request.

The public key is computed from entropy associated with the specified user account, using the [`nacl` (opens new window)](https://github.com/dchest/tweetnacl-js) implementation of the `X25519_XSalsa20_Poly1305` algorithm.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example-4) Example

#### [#](https://docs.metamask.io/guide/rpc-api.html#encrypting) Encrypting

The point of the encryption key is of course to encrypt things. Here's an example of how to encrypt a message using [`eth-sig-util` (opens new window)](https://github.com/MetaMask/eth-sig-util):

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-addethereumchain) `wallet_addEthereumChain`

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-4) Parameters

-   `Array`
    
    0.  `AddEthereumChainParameter` - Metadata about the chain that will be added to MetaMask.

For the `rpcUrls` and `blockExplorerUrls` arrays, at least one element is required, and only the first element will be used.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-6) Returns

`null` - The method returns `null` if the request was successful, and an error otherwise.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-6) Description

Creates a confirmation asking the user to add the specified chain to MetaMask. The user may choose to switch to the chain once it has been added.

As with any method that causes a confirmation to appear, `wallet_addEthereumChain` should **only** be called as a result of direct user action, such as the click of a button.

MetaMask stringently validates the parameters for this method, and will reject the request if any parameter is incorrectly formatted. In addition, MetaMask will automatically reject the request under the following circumstances:

-   If the RPC endpoint doesn't respond to RPC calls.
-   If the RPC endpoint returns a different chain ID when `eth_chainId` is called.
-   If the chain ID corresponds to any default MetaMask chains.

MetaMask does not yet support chains with native currencies that do not have 18 decimals, but may do so in the future.

#### [#](https://docs.metamask.io/guide/rpc-api.html#usage-with-wallet-switchethereumchain) Usage with `wallet_switchEthereumChain`

We recommend using this method with [`wallet_addEthereumChain`](https://docs.metamask.io/guide/rpc-api.html#wallet-addethereumchain):

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-switchethereumchain) `wallet_switchEthereumChain`

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-5) Parameters

-   `Array`
    
    0.  `SwitchEthereumChainParameter` - Metadata about the chain that MetaMask will switch to.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-7) Returns

`null` - The method returns `null` if the request was successful, and an error otherwise.

If the error code (`error.code`) is `4902`, then the requested chain has not been added by MetaMask, and you have to request to add it via [`wallet_addEthereumChain`](https://docs.metamask.io/guide/rpc-api.html#wallet-addethereumchain).

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-7) Description

Tip

See [above](https://docs.metamask.io/guide/rpc-api.html#usage-with-wallet-switchethereumchain) for how to use this method with `wallet_addEthereumChain`.

Creates a confirmation asking the user to switch to the chain with the specified `chainId`.

As with any method that causes a confirmation to appear, `wallet_switchEthereumChain` should **only** be called as a result of direct user action, such as the click of a button.

MetaMask will automatically reject the request under the following circumstances:

-   If the chain ID is malformed
-   If the chain with the specified chain ID has not been added to MetaMask

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-registeronboarding) `wallet_registerOnboarding`

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-8) Returns

`boolean` - `true` if the request was successful, `false` otherwise.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-8) Description

Registers the requesting site with MetaMask as the initiator of onboarding. Returns a Promise that resolves to `true`, or rejects if there's an error.

This method is intended to be called after MetaMask has been installed, but before the MetaMask onboarding has completed. You can use this method to inform MetaMask that you were the one that suggested installing MetaMask. This lets MetaMask redirect the user back to your site after onboarding has completed.

Instead of calling this method directly, you should use the [`@metamask/onboarding` library (opens new window)](https://github.com/MetaMask/metamask-onboarding).

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-watchasset) `wallet_watchAsset`

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-6) Parameters

-   `WatchAssetParams` - The metadata of the asset to watch.

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-9) Returns

`boolean` - `true` if the the token was added, `false` otherwise.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-9) Description

Requests that the user tracks the token in MetaMask. Returns a `boolean` indicating if the token was successfully added.

Most Ethereum wallets support some set of tokens, usually from a centrally curated registry of tokens. `wallet_watchAsset` enables web3 application developers to ask their users to track tokens in their wallets, at runtime. Once added, the token is indistinguishable from those added via legacy methods, such as a centralized registry.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example-5) Example

## [#](https://docs.metamask.io/guide/rpc-api.html#mobile-specific-rpc-methods) Mobile Specific RPC Methods

### [#](https://docs.metamask.io/guide/rpc-api.html#wallet-scanqrcode) `wallet_scanQRCode`

#### [#](https://docs.metamask.io/guide/rpc-api.html#parameters-7) Parameters

-   `Array`
    
    0.  `string` - (optional) A regular expression for matching arbitrary QR code strings

#### [#](https://docs.metamask.io/guide/rpc-api.html#returns-10) Returns

`string` - The string corresponding to the scanned QR code.

#### [#](https://docs.metamask.io/guide/rpc-api.html#description-10) Description

Requests that the user scans a QR code using their device camera. Returns a Promise that resolves to a string, matching either:

1.  The regex parameter, if provided
2.  An ethereum address, if no regex parameter was provided

If neither condition is met, the Promise will reject with an error.

MetaMask previously introduced this feature per the proposed [EIP-945 (opens new window)](https://github.com/ethereum/EIPs/issues/945). The functionality was temporarily removed before being reintroduced as this RPC method.

#### [#](https://docs.metamask.io/guide/rpc-api.html#example-6) Example
