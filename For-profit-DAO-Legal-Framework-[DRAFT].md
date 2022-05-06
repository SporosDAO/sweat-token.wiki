__Note__: This document does not provide any legal or financial advise. It should be only used for educational purposes.


There are 3 main regulatory aspects to consider when creating a DAO: legal entity, securities compliance and tax compliance.

Web3 is an emerging field of legal research and lobbying. Government regulators in the US have not yet introduced clear guidelines and legislature that fit the egalitarian nature of DAOs. Still there are several best practices that are becoming popular and allow DAOs to be in a much better position than they would be without any proactive effort for legal protection, securities and tax compliance. The following reports provide a good introduction to this subject as of May 2022:
- [a16z DAO Legal Framework](https://a16z.com/wp-content/uploads/2021/10/DAO-Legal-Framework-Jennings-Kerr10.19.21-Final.pdf)
- [LeXpunK Legal Defense Protocol](https://github.com/LeXpunK-Army/LeXpunK_DAO_Defense_Protocol/blob/main/Operator's%20Manual%20-%20LeXpunK%20Legal%20Defense%20Protocol.pdf)
- [The Taxation of Decentralized Finance](https://www.friedfrank.com/siteFiles/Publications/Schwartz%20(02-07-2022).pdf)

KaliDAO provides one possible solution to the legal entity aspect of _for-profit_ DAOs. [KaliDAO's Ricardian Series LLC](https://docs.kalidao.xyz/#kalico-ricardian-llc) approach enables new DAOs to be created with a click of a button by minting an NFT for a series LLC under the Ricardian Master LLC. Each NFT is attached to a new instance of the [KaliDAO](https://github.com/kalidao/kali-contracts/blob/main/contracts/KaliDAO.sol) smart contract which provides a number of benefits and flexibilities for web3 builders to get started. These include:

- tokenized votes as ERC-20 assets, which can be transferable or non-transferable
- delegateable votes to representatives
- customizable governance settings, such as voting periods and approval thresholds
- quorum, supermajority threshold settings, which can be assigned to proposal types
- gas-less metaTX support for voting and token transfers
- extension support, including fundraising by token sale or 'tribute', whitelisting, and 'ragequit'
- treasury support, including ETH, ERC-20, NFT and ERC-1155

SporosDAO builds on the KaliDAO foundation and tries to address the other two regulatory aspects: securities and tax compliance. SporosDAO is mainly focused on web3 devcos in a very early bootstrapping stage, when founders and several contributors get together to solve a problem that they are passionate about.

The following diagram illustrates the high level architecture of the SporosDAO stack.

[![](https://mermaid.ink/img/pako:eNptU11r2zAU_SsXwcCFZmZ7DGNgkg7KAilNt5e5D4p0bYvow8jXWUzd_z5Jtru2Wx7ClXTOued--IkJJ5GtWaXdb9FwT_CwLS2E37bY_9rieeNiBLvdBiq-rvjq2Cstla3hEVarFezvsn2LnlO8KmqPaNDSjO2Ed1rD1YtionxzvZXosyXoIAfpLheUYNAc48VMN0rjTN7fBe5XGLeoseaEHZxdyjnCd65VFv9igoOJRWycJc_F4iMWubgQWolT4kDjsYKSNURtt87zWlHTHz8KZ3KNlyCWR1TJAmRRX3RL9tbVThlFwbaSvVDcDyB7GsalwAmbuOrYk_PZq3i2SM7p7gq-JLnpDeEMtTsDuRPabqrzH6kpf-gFvgbIom2zGyvhR4c-neY0xh1jTydWy4c4rDfSqTHp9fOnDyCcb4H4ZXzgl5-815SFAFI0C2onTlfvqLe26z23ArOXaEZXyi8DnXuTCIUQ4UTc0vT29zxZCQ5Cb3UY93h7f0geip4a5xUNebj5j-QY10SPBYUeWRwmwFLF5PL-8L5kia12wxj7VdrSsmtm0BuuZPhCniK4ZNSEBS_ZOoQSqygWd-E5QPtWhr28kSpkZKFY3eE142FGh8EKtibf4wLaKl57bmbU8x_fcCqZ)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNptU11r2zAU_SsXwcCFZmZ7DGNgkg7KAilNt5e5D4p0bYvow8jXWUzd_z5Jtru2Wx7ClXTOued--IkJJ5GtWaXdb9FwT_CwLS2E37bY_9rieeNiBLvdBiq-rvjq2Cstla3hEVarFezvsn2LnlO8KmqPaNDSjO2Ed1rD1YtionxzvZXosyXoIAfpLheUYNAc48VMN0rjTN7fBe5XGLeoseaEHZxdyjnCd65VFv9igoOJRWycJc_F4iMWubgQWolT4kDjsYKSNURtt87zWlHTHz8KZ3KNlyCWR1TJAmRRX3RL9tbVThlFwbaSvVDcDyB7GsalwAmbuOrYk_PZq3i2SM7p7gq-JLnpDeEMtTsDuRPabqrzH6kpf-gFvgbIom2zGyvhR4c-neY0xh1jTydWy4c4rDfSqTHp9fOnDyCcb4H4ZXzgl5-815SFAFI0C2onTlfvqLe26z23ArOXaEZXyi8DnXuTCIUQ4UTc0vT29zxZCQ5Cb3UY93h7f0geip4a5xUNebj5j-QY10SPBYUeWRwmwFLF5PL-8L5kia12wxj7VdrSsmtm0BuuZPhCniK4ZNSEBS_ZOoQSqygWd-E5QPtWhr28kSpkZKFY3eE142FGh8EKtibf4wLaKl57bmbU8x_fcCqZ)


