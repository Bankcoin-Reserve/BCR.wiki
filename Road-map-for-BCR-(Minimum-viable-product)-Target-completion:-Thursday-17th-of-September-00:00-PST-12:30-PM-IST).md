# Road map for BCR

# High-level
1. Create a test network to verify the ability to control the PIVX blockchain code, systems, and communication.
2. Create the mainnet network systems that will be populated with the updated codebase and seeded.
3. Cold-wallet staking with 1,000,000 BCR evenly distributed to 8 to 10 mainnet nodes.
4. Litepaper documentation overview of BCR blockchain
5. Blockbook blockchain explorer for BCR mainnet blockchain (explorer.bcr-gold.io)
6. bcr-gold.io content update to the new specification

## Server Ports * (unless Rish changes) from chainparamsbase.cpp [source code file]
* Mainnet PIVX 51473 -> BCR 51423
* Testnet PIVX 51475 -> BCR 52425  (Low-priority, we will circle back around and create a testnet "next-week" or earliest convenience)
* 

> ### Mainnet seeds
> * 8 servers will be published, 4 of these will have testnet available
> * **Testnet seed nodes:** earth.bankcoinreserve.io, wind.bankcoinreserve.io, fire.bankcoinreserve.io, water.bankcoinreserve.io
> * **Mainnet seed nodes:** wood.bankcoinreserve.io, metal.bankcoinreserve.io, vacuum.bankcoinreserve.io, supremacy.bankcoinreserve.io, _plus the testnet seed locations_
> * These machines will be available on the Google Cloud Platform. Each machine will be its own project, with identical configurations.

_* Used by Brandon to configure the 8 initial servers (docs todo [])_

## Testing Network (Step 1 of the high-level plan)

1. Rish: Create test genesis from PIVX fork with 1000 initially created coins, 2000 ceiling "soft-limit with the burning of any additional coins used to run the network." _**_

2. Rish: On success, plan to push the codebase into the Bankcoin-Reserve/PIVX repository. Once this is done, let us tag this with the tag "BCR-Testing."

3. Rish: Move forward to configure the system:

 > * 3 Million Initial coins / 6 million coin total soft-circulation [Tag codebase with "BCR-Launch"]
 > * Proof of Staking with a minimum staking of coins at 10,000 coins


4. Rish: As part of the test process, please document the steps required to create the Genesis block. Let's work on a strategy so as to have step-by-step instructions for **Nathanael** to be taken through a process to create us a public key that will be used in your final genesis import of the "BCR-Launch" tagged release. This will be something that he can accomplish ASAP, and we should be developing the thoughts required for him to either store or burn that key. If you would like me to step up and build a script that will produce us a key that is burnt or stored securely. Maybe you have some additional information that I could use to get this step moving forward for us.

> * Genesis Block Creation Tool: https://github.com/Bankcoin-Reserve/node-genesis-block

5. Rish: Please, verify that this tool will be useful, and we will work to get a process that will create a strong network genesis. We should identify the parameters for the tool during testing at which time you will create one locally for the test network. Furthermore, there appear to be many keys associated with the mainnet in chainparams.cpp. What is the best approach to this? Let's be safe, but we should not sacrifice turnaround time.

_** Notes: Develop locally or where it is convenient to get it going. Let Brandon Wilkins know of anything you require or will help you (call my cellular phone +1-805-455-7407 anytime, or on WhatsApp/Signal, do not hesitate to brute force me at all contact locations. Email: brandon@adgee.se)._

6. Brandon: will recompile the MacOSX/Windows wallets and document the process to do so. We will work on creating the Android and IOS applications on the next set of release steps as this will take additional time to test. The recompiled clients will be rebranded with the Bankcoin Reserve and BCR ticker and made available on the updated https://bankcoinreserve.io site, initially to be hosted at bcr.adgee.se for verification and resolution of the final domain without the requirement to access the current hosting provider. We have Cloudflare access to the DNS and simplifies the final approval and migration of traffic.


## Mainnet Network (Step 2 of the high-level plan)


## Cold-wallet staking (Step 3 of the high-level plan)
Enable the Proof of Stake with 10,000 BCR mainnet coins across 8 nodes. These coins will be in cold storage while they perform their duty. 

> * See the configuration process https://github.com/Bankcoin-Reserve/PIVX-SPMT

## Documentation/lite paper (Step 4 of the high-level plan)

> * Add documentation from https://pivx.org/ and updated for the BCR Mainnet configuration
> * See existing Master node setup guide https://pivx.org/knowledge-base/masternode-setup-guide/
> * https://github.com/Bankcoin-Reserve/BCR/blob/master/doc/release-process.md Release Process

## Blockbook blockchain explorer (Step 5 of the high-level plan)
Integration of the Blockbook blockchain explorer for the BCR blockchain.

```
# Installation Debian 9 25 GB SSD (e2-small post-build)

- Install Docker https://docs.docker.com/engine/install/debian/
- Install build tools

```

> * https://wiki.trezor.io/User_manual:Running_a_local_instance_of_Trezor_Wallet_backend_(Blockbook)
> * e2-medium with 25 GB SSD. Deployed to Germany.
> * Search for Block, Transaction, Address, XPub
> * https://github.com/Bankcoin-Reserve/blockbook
> * https://github.com/trezor/blockbook/blob/master/docs/ports.md
> * https://github.com/trezor/blockbook/blob/master/docs/config.md
> * https://github.com/trezor/blockbook/blob/master/configs/coins/pivx.json
> * https://github.com/trezor/blockbook/blob/master/configs/coins/pivx_testnet.json

## bcr-gold.io (Step 6 of the high-level plan)
Update site content to support the new chain.

> * Manifesto, Road Map, Features, White Papers, Coin Configuration, Coin Specs, Resources





