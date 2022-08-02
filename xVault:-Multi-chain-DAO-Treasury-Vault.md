
# The Problem

As of June, 2022, it is not clear how a DAO (and specifically a KaliDAO) can manage treasury assets across multiple ETH secured chains. There are several issues related to that as described in [this thread](https://twitter.com/SporosDAO/status/1539223646295805953). Related discord discussion in public Kali channel [here](https://discordapp.com/channels/923399898769018921/941909391920222248/988560081903812619).

# Possible Solution

One way forward seems to include the following steps:

1. Develop a `TreasuryVault` contract and allow DAOs to deploy it via [extension proposal](https://medium.com/@ivelin.atanasoff.ivanov/how-to-write-and-test-a-kalidao-extension-aa686193120a) on the exact same address on all ETH secured chains. Possibly using [`CREATE2`](https://docs.openzeppelin.com/cli/2.8/deploying-with-create2) (as suggested by [@2d_eddie](@2d_eddie)) or [this EIP-1820 method](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1820.md#deployment-method).
    - Some security traps with CREATE2 implementations are discussed [here](https://consensys.net/diligence/blog/2019/02/smart-contract-security-newsletter-16-create2-faq/) and [here](https://medium.com/@0age/the-promise-and-the-peril-of-metamorphic-contracts-9eb8b8413c5e).
    - Thorough review of main CREATE2 use cases [here](https://blog.openzeppelin.com/getting-the-most-out-of-create2/)
    - [EIP-2470: Singleton Factory](https://eips.ethereum.org/EIPS/eip-2470) using Create2
    - [Minimal Proxy Contract](https://blog.openzeppelin.com/deep-dive-into-the-minimal-proxy-contract/) pattern to save gas on deploying the same contracts to multiple addresses.
    - [xdeployer](https://www.npmjs.com/package/xdeployer?activeTab=readme) a Hardhat plugin for safe use of CREATE2.
    - [create2deployer](https://github.com/pcaversaccio/create2deployer) smart contract deployed across 20 EVM chains to help with CREATE2 deployments. 
1. Potentially implement [ERC 4626](https://eips.ethereum.org/EIPS/eip-4626) as a Tokenized Vault Standard that allows integrating the vault on each chain with other apps.
1. Use [Connext/Nomad](https://twitter.com/ConnextWeekly/status/1539292404834086918) or [Layer0](https://layerzero.gitbook.io/docs/guides/master/how-to-send-a-message) cross chain messaging to enable a DAO to initiate transactions from its native deployment chain (e.g. Arbitrum One) to any of its vaults deployed on the same or other ETH secured chains. Specifically enable:
    - Transfering assets from any DAO vault (e.g. Optimism) to any address on the same chain (Optimism) or (optional) other ETH secured chains (e.g. zkSync).
    - Bridging assets from a DAO vault on one chain to a DAO vault on another chain.
    - Staking assets from a DAO vault.
    - DAO would fund these transactions with the native gas of the chain it's deployed on. Connext will handle payments to relayers and bridges to complete the transactions on target chains.


# Downstream Applications

One possible downstream benefit includes implementing 21% tax withhodling for treasury assets of for-profit DAOs with c-corp tax treatment. For example a `TaxVault` contract can be given 21% stake in all DAO's cross-chain vaults. Periodically (once a month or quarter) the tax vault contract can automatically redeem, lock or stake assets of the DAO vaults to ensure there is enough available to pay taxes at the end of the year.
