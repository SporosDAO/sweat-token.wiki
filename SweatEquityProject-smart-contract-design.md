
`SweatEquityProject` is a smart contract extension for KaliDAO that allows DAO members to delegate project management powers to a an on-chain address owner (e.g. wallet/person or multisig/committee). Typical interactions with `SweatEquityProject` are described in [Budgeting and Contributor Rewards workflows](https://github.com/SporosDAO/sweat-token/wiki/Budgeting-and-Contributor-Rewards-workflows).

`SweatEquityProject` derives properties from several other [KaliDAO](https://github.com/lexDAO/Kali) extensions: 
[`CrowdSale`](https://github.com/lexDAO/Kali/tree/main/contracts/extensions/crowdsale), 
[`Tribute`](https://github.com/lexDAO/Kali/tree/main/contracts/extensions/tribute) and [`KaliShareManager`](https://github.com/kalidao/kali-contracts/tree/main/contracts/extensions/manager).

For background [here is a discord discussion](https://discord.com/channels/923399898769018921/941909391920222248/967879345081298964) on this topic with the KaliDAO team.


Properties reusable from CrowdSale are:
1. Timeboxing of the project.
2. Setting limit of DAO tokens that can be minted during the project.
3. Delegating management to a WhiteListManager for people who can participate.

Properties reusable from Tribute:

4. Allow contributors to submit NFT ownership in exchange for DAO sweat tokens.
  - Transfer of the NFT will signify transfer of ownership of the underlying IP and materials associated with the contribution.
  - The NFT will have metadata about the essence of the work and IP rights such as: 
    - contributor blockchain address
    - skillset hash tags
    - reference hash to on-chain copy of [Contributor License Agreement](https://en.wikipedia.org/wiki/Contributor_License_Agreement) (CLA)
    - reference hash to on-chain [Developer Certificate of Origin](https://en.wikipedia.org/wiki/Developer_Certificate_of_Origin) (DCO)

`SweatEquityProject` contract could work as follows:

5. Extend WhiteListManager to ProjectManager. 
  - It will specify the person (wallet address or multisig) elected by the DAO to manage the SweatEquityProject.
6. Only whitelisted accounts (presumably contributors who the project manager invited to the project) can submit an NFT with proof-of-contribution.
7. Tributes initiated by contributors will be gated by the project manager. Before a tribute is executed, it will require a project manager's approval. 
  - For this we could potentially use EIP 4494 (permit for NFTs) to allow contributors to submit request and have project managers approve the swap with DAO tokens.
  - The tribute transaction will have a reference to the on-chain hash of the legal sweat equity agreement (e.g. [Profit Interest grant or a Warrant](https://www.dlapiperaccelerate.com/knowledge/2017/profits-interest-grants.html)).
  - Executing the tribute with signatures from the contributor and the project manager (as a delegate of the DAO) will constitute a legal transfer of services and IP in exchange for DAO(LLC) equity.
  - Note: here is a link to related thread with dework on their proof-of-work NFTs: 
https://discord.com/channels/918603668935311391/967206406426075187/967419120083673118
8. For gas and effort optimization, a project manager may review and approve/reject a batch of offered tributes on a weekly basis.


This seems to accomplish what we need:

9. DAO token remains non-transferable.
10. Decision for project management is delegated to one account or multisig.
11. The project manager does not take custody of DAO tokens at any time during the project. Reducing income tax liability.
12. It gives us on-chain accounting for usage of DAO tokens for work performed.
13. Provides traceable and immutable public record for the transfer of IP and materials from contributor to DAO(LLC).
14. Provides traceable and immutable public record for exchange of services and IP for equity.
15. Enables early stage governance decentralization based on merits (instant sweat equity voting power).

Class diagram proposal for `SweatEquityProject` follows:

[![](https://mermaid.ink/img/pako:eNp9U8tuwjAQ_JXIpyCFH8ihUh-oqtqqFVTikstib8DFsVPbKUKUf-_mJRwI-OBYntnZmdg-MG4EspRxBc49SVhbKDId0Xh5BSWXG-lRSeffQcMabTSd_t1Fn9Z8I-_3Wno7NzI9Tp_SOFDRoQXrMSyNyhGleuiqWBHsStTiTRbSnyABHiOBIJTU2G4feyzToY3FDsHPfirp913bQ09oSEY7byvujY1v2pqEVa5akZ34PGLZLSaBPmiOKh5BjL4vafsXxTg6x1p7iHZJ60WY8VmuH432Fm6EG6ZJaqwp-EJbuJFwD1LEuTVFIyxXFWlcxLrNAc6xvKITBM1ztBQg9iagJJFvfNF_UPvRq3bq0BQH7EDmMhZJmfwjXxq7PbeV1OfXgwOPFhWCwznuwAp37jSsuu6XDo0lrCCfIAW9teY5ZMxvsMCMpbQUYLcZy_SReFVZ3_CZkNSBpTkohwkD6rfYa85SOlTsSd177VjHf1GISQM)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNp9U8tuwjAQ_JXIpyCFH8ihUh-oqtqqFVTikstib8DFsVPbKUKUf-_mJRwI-OBYntnZmdg-MG4EspRxBc49SVhbKDId0Xh5BSWXG-lRSeffQcMabTSd_t1Fn9Z8I-_3Wno7NzI9Tp_SOFDRoQXrMSyNyhGleuiqWBHsStTiTRbSnyABHiOBIJTU2G4feyzToY3FDsHPfirp913bQ09oSEY7byvujY1v2pqEVa5akZ34PGLZLSaBPmiOKh5BjL4vafsXxTg6x1p7iHZJ60WY8VmuH432Fm6EG6ZJaqwp-EJbuJFwD1LEuTVFIyxXFWlcxLrNAc6xvKITBM1ztBQg9iagJJFvfNF_UPvRq3bq0BQH7EDmMhZJmfwjXxq7PbeV1OfXgwOPFhWCwznuwAp37jSsuu6XDo0lrCCfIAW9teY5ZMxvsMCMpbQUYLcZy_SReFVZ3_CZkNSBpTkohwkD6rfYa85SOlTsSd177VjHf1GISQM)
