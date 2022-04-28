
`SweatEquityProject` is a smart contract extension for KaliDAO that allows DAO members to delegate project management powers to a an on-chain address owner (e.g. wallet/person or multisig/committee). A typical interaction with `SweatEquityProject` is described [here](https://github.com/SporosDAO/sweat-token/wiki/Budgeting-and-Contributor-Rewards-workflows).

`SweatEquityProject` derives properties from two other [KaliDAO](https://github.com/lexDAO/Kali) extensions: 
[`CrowdSale`](https://github.com/lexDAO/Kali/tree/main/contracts/extensions/crowdsale) and 
[`Tribute`](https://github.com/lexDAO/Kali/tree/main/contracts/extensions/tribute).

For background [here is a discord discussion](https://discord.com/channels/923399898769018921/941909391920222248/967879345081298964) on this topic with the KaliDAO team.


Properties reusable from CrowdSale are:
1. Timboxing of the project.
2. Setting limit of DAO tokens that can be minted during the project.
3. Delegating management to a WhiteListManager for people who can participate.

Properties reusable from Tribute:
4. Allow people to submit an NFT in exchange for DAO tokens


The way that the SweatEquityProject contract could work:
5. Extend WhiteListManager to ProjectManager. 
  - It will specify the person (wallet address or multisig) elected by the DAO to manage the SweatEquityProject.
6. Only whitelisted accounts (presumably contributors who the project manager invited to the project) can submit an NFT with proof-of-contribution.
7. Tributes from contributors will be gated by the project manager. Before a tribute is executed, it will require a project manager's approval. 
  - For this we could potentially use EIP 4494 (permit for NFTs) to allow contributors to submit request and have project managers approve the swap with DAO tokens.
  - Related thread with dework on their proof-of-work NFTs: 
https://discord.com/channels/918603668935311391/967206406426075187/967419120083673118
8. For gas and effort optimization, a project manager can review and approve/reject a batch of offered tributes on a weekly basis.

This seems to accomplish what we need:
9. DAO token remains non-transferable.
10. Decision for project management is delegated to one account or multisig.
11. The project manager does not take custody of DAO tokens at any time during the project. Reducing income tax liability.
12. It gives us on-chain accounting for usage of DAO tokens for work performed
13. Enables early stage governance decentralization based on merits (instant sweat equity voting power).

Please let me know if this seems reasonable or crazy