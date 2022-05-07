__Note__: This document does not provide any legal or financial advise. It should be only used for educational purposes.


There are 3 main regulatory aspects to consider when creating a DAO: legal entity, securities compliance and tax compliance.

Web3 is an emerging field of legal research and lobbying. Government regulators in the US have not yet introduced clear guidelines and legislature that fit the egalitarian nature of DAOs. Still there are several best practices that are becoming popular and allow DAOs to be in a much better position than they would be without any proactive effort for legal protection, securities and tax compliance. The following reports provide a good introduction to this subject as of May 2022:
- [a16z DAO Legal Framework](https://a16z.com/wp-content/uploads/2021/10/DAO-Legal-Framework-Jennings-Kerr10.19.21-Final.pdf)
- [LeXpunK Legal Defense Protocol](https://github.com/LeXpunK-Army/LeXpunK_DAO_Defense_Protocol/blob/main/Operator's%20Manual%20-%20LeXpunK%20Legal%20Defense%20Protocol.pdf)
- [The Taxation of Decentralized Finance](https://www.friedfrank.com/siteFiles/Publications/Schwartz%20(02-07-2022).pdf)

KaliDAO provides one possible solution to the legal entity aspect of _for-profit_ DAOs. [KaliDAO's Ricardian Series LLC](https://docs.kalidao.xyz/#kalico-ricardian-llc) approach enables new DAOs to be created with a click of a button by minting an NFT for a series LLC under the Ricardian Master LLC. Each NFT is attached to a new instance of the [KaliDAO](https://github.com/kalidao/kali-contracts/blob/main/contracts/KaliDAO.sol) smart contract which provides a number of benefits and [features](https://docs.kalidao.xyz/#features)for web3 builders to get started.

SporosDAO builds on the KaliDAO foundation and tries to address the other two regulatory aspects: securities and tax compliance. SporosDAO is mainly focused on web3 devcos in a very early bootstrapping stage, when founders and several contributors get together to solve a problem that they are passionate about.

The following diagram illustrates the high level architecture of the SporosDAO stack.

[![](https://mermaid.ink/img/pako:eNptU11r2zAU_SsXwcCFZmZ7DGNgkg7KAilNt5e5D4p0bYvow8jXWUzd_z5Jtru2Wx7ClXTOued--IkJJ5GtWaXdb9FwT_CwLS2E37bY_9rieeNiBLvdBiq-rvjq2Cstla3hEVarFezvsn2LnlO8KmqPaNDSjO2Ed1rD1YtionxzvZXosyXoIAfpLheUYNAc48VMN0rjTN7fBe5XGLeoseaEHZxdyjnCd65VFv9igoOJRWycJc_F4iMWubgQWolT4kDjsYKSNURtt87zWlHTHz8KZ3KNlyCWR1TJAmRRX3RL9tbVThlFwbaSvVDcDyB7GsalwAmbuOrYk_PZq3i2SM7p7gq-JLnpDeEMtTsDuRPabqrzH6kpf-gFvgbIom2zGyvhR4c-neY0xh1jTydWy4c4rDfSqTHp9fOnDyCcb4H4ZXzgl5-815SFAFI0C2onTlfvqLe26z23ArOXaEZXyi8DnXuTCIUQ4UTc0vT29zxZCQ5Cb3UY93h7f0geip4a5xUNebj5j-QY10SPBYUeWRwmwFLF5PL-8L5kia12wxj7VdrSsmtm0BuuZPhCniK4ZNSEBS_ZOoQSqygWd-E5QPtWhr28kSpkZKFY3eE142FGh8EKtibf4wLaKl57bmbU8x_fcCqZ)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNptU11r2zAU_SsXwcCFZmZ7DGNgkg7KAilNt5e5D4p0bYvow8jXWUzd_z5Jtru2Wx7ClXTOued--IkJJ5GtWaXdb9FwT_CwLS2E37bY_9rieeNiBLvdBiq-rvjq2Cstla3hEVarFezvsn2LnlO8KmqPaNDSjO2Ed1rD1YtionxzvZXosyXoIAfpLheUYNAc48VMN0rjTN7fBe5XGLeoseaEHZxdyjnCd65VFv9igoOJRWycJc_F4iMWubgQWolT4kDjsYKSNURtt87zWlHTHz8KZ3KNlyCWR1TJAmRRX3RL9tbVThlFwbaSvVDcDyB7GsalwAmbuOrYk_PZq3i2SM7p7gq-JLnpDeEMtTsDuRPabqrzH6kpf-gFvgbIom2zGyvhR4c-neY0xh1jTydWy4c4rDfSqTHp9fOnDyCcb4H4ZXzgl5-815SFAFI0C2onTlfvqLe26z23ArOXaEZXyi8DnXuTCIUQ4UTc0vT29zxZCQ5Cb3UY93h7f0geip4a5xUNebj5j-QY10SPBYUeWRwmwFLF5PL-8L5kia12wxj7VdrSsmtm0BuuZPhCniK4ZNSEBS_ZOoQSqygWd-E5QPtWhr28kSpkZKFY3eE142FGh8EKtibf4wLaKl57bmbU8x_fcCqZ)

# Modified LLC Operating Agreement

The SporosDAO LLC Operating Agreement will be consistent with the KaliCo Ricardian LLC [Master LLC Operating Agreement](https://gateway.pinata.cloud/ipfs/QmUDZw3ALFXcbHvUseyjLeq8AbXDrQwfrwCdgL6XngiNnt) and will modify the initial Series LLC Operating Agreement [Schedule C of KaliCo Ricardian LLC Company Agreement]. The updated SporosDAO Series LLC Operating Agreement will address the following key provisions:
- Identifies / doxxes the initial founding members of the SporosDAO LLC.
  + These members will be responsible for:
    + Obtaining Tax ID (EIN) on behalf of the LLC.
    + Filing Form 8832 to elect c-corp tax treatment for the LLC in order to simplify tax filing. 21% flat corporate tax on behalf of the company. No K-1s for individual members with pass through tax obligations from the LLC that they'd have to personally carry without 8832 election.
    + If necessary, establish a bank account on behalf of the LLC linked to the DAO on-chain treasury.
- Clarifies that there are no other members with any interest in the SporosDAO LLC.
- Irrevocably delegates voting on behalf of all SporosDAO LLC members to [its KaliDAO smart contract](https://app.kalidao.xyz/daos/0x28FEac06Dc72188b385478b507f7c7a39a7026d5#) with Arbitrum One (Ethereum secured Level 2 chain) mainnet address [`0x28FEac06Dc72188b385478b507f7c7a39a7026d5`](https://arbiscan.io/address/0x28FEac06Dc72188b385478b507f7c7a39a7026d5).
  + This clause protects DAO token holders from concentrated decision power of LLC members.
- Limits fiduciary duties and managerial responsibilities of SporosDAO LLC members.
  + This protects doxxed members from being liable for decisions that the DAO executes via on-chain vote against doxxed member's interests.
  + Since all voting is irrevocably delegated to the smart contract, doxxed LLC members have very limited ability to act on behalf of the LLC without an approval vote from smart contract token holders.
  + doxxed members can be expected to interact with accountants to file taxes on behalf of the LLC.
  + doxxed members can also be expected to interact with attorneys on matters concerning the LLC interests.
  + There may not be any other responsibilities that doxxed LLC members are authorized and expected to perform on behalf of the LLC.

# Automated Tax Vault

Having a predictable 21% corporate tax target, the DAO can implement an automated tax withholding contract that continuously tops up a Tax Vault which will be only unlocked by LLC authorized accountants (or doxxed members) to initiate bank payment to Tax Authorities (IRS).

[This a16z paper](https://a16z.com/wp-content/uploads/2021/10/DAO-Legal-Framework-Jennings-Kerr10.19.21-Final.pdf) suggest one possible way to implement this (page 23):

> __Potentially Automated Tax Calculation__:
> The calculation of tax could be written into the smart contracts at a 21% rate calculated on any disposition
of treasury tokens (e.g., treasury diversification sales, token swaps with other DAO treasuries, a hard fork
of the governance token or to deposit the funds in a wallet of 501(c)(4) entity associated with the DAO),
which could be converted into stablecoins and deposited in the entity’s wallet for the purpose of paying
taxes.
> By writing the 21% rate into any treasury transaction that would result in the recognition of income tax,
the DAO would not need to authorize specific proposals to elect to pay taxes, it would be automatic to
any taxable event that gave rise to income tax obligations on the treasury tokens, including proposals
enacted through governance. In the event the 21% withholding ended in a surplus, the terms of the entity
would dictate that the overages be returned to the treasury.
> In the proposed structures, the entity would be paying income tax in a situation where not only was
income tax not being paid previously, but where a clear taxpayer or obligation to pay income tax had yet
to be definitively established. As the proposed entity structures results in dominion and control of the
treasury assets, they establish a clearly identifiable and appropriate taxpayer for income tax purposes. 

