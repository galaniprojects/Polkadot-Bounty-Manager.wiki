

# **Funding Proposal: Bounty Hub**

**Proponent:** Galaniprojects GmbH

**Address:** 143A8aK5Sdiyw8eHMbGKRWz1VdKg75BG2SRVXTFwyHjuujCE

**Date:** 13/05/2025

**Requested Funding:** 98,905 USDC (89,040€, 1€ ~ 1.11USDC on 13/05/2025)

**Short description:** 

This is a funding proposal for the first milestone of development for Bounty Hub. It describes development of a backend to allow multisig management and simplified log in features, along other smaller improvements, to evolve Bounty Manager into a comprehensive one-stop application for bounties, to allow easy onboarding for new subject matter experts and seamless hassle free user experience.

**Project Category/Type:** Software Development

**Contact:** [bountymanager@galaniprojects.com](mailto:bountymanager@galaniprojects.com)




# Context

​The Polkadot bounty system is instrumental in funding initiatives that enhance the network's growth and innovation, by assigning subject matter experts (curators) to overlook and correctly distribute funds of a budget (bounties). 

With the advent of Jam and Polkadot growing into the Hub and Cloud entities and bounties continuing to evolve alongside them, with the goal of becoming the primary funding mechanism of the Treasury, it is increasingly important to provide a seamless experience for teams seeking support for their ideas. This includes the ability to easily explore available funding opportunities, understand eligibility and scope, and navigate the application process.

Equally vital will be the onboarding of new subject matter experts into curator roles. To scale the bounty system effectively, we must offer accessible, no-code, and jargon-free tools that enable curators to manage responsibilities without technical overhead.

Following this [discussion](https://forum.polkadot.network/t/bounty-hub-discussion-vision/12469) to evolve Bounty Manager from an administrative tool into the one-stop-shop Bounty Hub, this proposal details funding for the first milestone, to streamline curator UX by including multisig management, various additions and improvements and maintenance requirements.

![Bhub_Macbook+iPhone](https://github.com/user-attachments/assets/a025ab2c-8255-4e1a-88e9-2644c122a760)

*A one-stop-shop app for bounties.*


# Bounty Hub Milestone 1 - Curator UX


## Multisig Management Functionality

Bounty Manager already simplifies on-chain bounty actions, offering curators an easy-to-use interface with two-click workflows for initiating transactions. However, the current process still relies on external multisig management tools for transaction confirmation. This means that curators must leave the platform to approve transactions, and co-signers are similarly required to use third-party tools with no interaction with Bounty Manager itself.

While this fragmented approach may suffice for those already familiar with the Polkadot ecosystem, it presents a significant challenge for newcomers, or non technical users.

To address this, we plan to integrate multisig management functionality directly into Bounty Manager. We envision a workflow where every stage—from transaction creation to final approval—takes place entirely within Bounty Manager. This will remove the need to switch tools and will streamline the curator experience into a single, accessible system.

To ensure privacy and system security, no private user data will be stored at any point. The stored data will be strictly limited to transaction context, necessary for multisig coordination. Once a transaction has been fully confirmed or cancelled, the associated data will be automatically deleted from the database.

![Screenshot 2025-05-09 at 15 23 31](https://github.com/user-attachments/assets/35fadbee-53b5-4c8a-a440-522aa73af068)

*Bob can see that a pending transaction for a payout is there to review.*

## Simplified Log-In

We aim to further simplify the login process and user address selection. We currently use an ecosystem standard signer, where after choosing the wallet of choice, a list of available accounts in the wallet is displayed and the user selects one. A user with multiple addresses in their wallet needs to scroll through them and find the correct bounty associated account manually.

 
We will simplify the process, by automatically highlighting any bounty associated addresses in the wallet and sorting to the top of the list, as seen in the sample image. The user will see the index of the associated bounty next to the address, along with a notification icon for pending transactions in that bounty.



## Notifications

We will introduce a notification pop-up system, where users are notified at sign in of pending transactions requiring confirmation. As soon as one signatory starts a payment transaction, the UI will show the notification for the remaining signatories.

This can be further expanded in future milestones, to include a connection to a messaging system, and send a real world off-chain notification to e.g. Telegram or email to inform the signatories.

![Screenshot 2025-05-09 at 15 30 14](https://github.com/user-attachments/assets/037d7cd1-2023-447d-95cc-7973bcb93957)

*In Bob's wallet, the Bob and Bob Backup accounts are curators to bounties 85, 88 and 22 respectively, highlighted at the top with notification icons for pending transactions.*


## Prototype Demonstration

Follow the Figma link for a clickable prototype demonstration of how we visualize these features: [Prototype User Flow](https://www.figma.com/proto/gcZOKpx5IwW2vuq9M0aMZW/M3-Bounty-Manager-v2.0?page-id=59770%3A22689&node-id=59795-6579&p=f&viewport=-1421%2C1273%2C0.71&t=Gn6kdEAxKbvD3sM9-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=59795%3A6579).


# Ecosystem Fit & Community Feedback

We see Bounty Manager being in an opportune position to fill the ecosystem gap, for a dedicated bounties interface, where users can explore bounties, find ways to interact with the curators and see under which umbrella where their project or idea could receive funding. 

The development of this milestone would be the first step in that direction, making the UX for curators as simple and easy as possible, solving complexity issues of blockchain transactions. 

With the backend in place, we will be enabled to broaden the scope of the tools operations as described in our roadmap below. 

## Curator Feedback 
Otar (curator in IBP, Paseo Developer Testnet, Fast Grants and Open Source grants bounties) - *As a curator for several bounties, I’ve been testing the tool and providing feedback during its development. Once fully developed, I see it becoming helpful for ops and managing multiple bounties. Definitely encourage other curators to try it out and share their input too!*

Games Bounty Curators - *The tool is not only practical for our daily workflows, but it can also serve as an accessible gateway for newcomers to understand and engage with Polkadot. The features for multisig abstraction align closely with ideas we explored during our  discussions.*

Meetups Bounty Curators- *In close contact with our team, the curators have been testing the platform and discussing features to implement for daily use.* 




# Milestone Deliverables Breakdown


## Backend Development

To enable integrated multisig management, we will introduce a backend infrastructure. At the core of it will be an indexer tracking relevant multisig transactions and events. It will continuously monitor and track activity, allowing the dApp to stay in sync with pending approvals and confirmations in real time.

In parallel, we will implement a database to temporarily store call data for transactions initiated through Bounty Manager. The data will then be linked to the relevant addresses. This allows us to present each signatory with a clear confirmation interface, with full details about the pending transaction.


## Frontend Development

With the addition of the integrated multisig functionality introduced with the backend, the UI must be updated to support the end-to-end workflows within Bounty manager. \
This will include components to view pending multisig actions, signing and rejecting transactions, notifications, the new wallet account selector and tracking transaction confirmations. 

ConcurrentlyIn parallel, we want to continue refining the tool and make small improvements where we see fit, such as including search and filtering functionalities to the main bounties page. 

We also want to ultimately translate all Polkadot specific terms into common web2 financial language, for any user to be able to understand, making it easier for new subject matter experts to jump into the bounties system.


## User Research and Outreach

As part of this milestone, we will dedicate time and effort to continue engaging with existing and emerging bounty curators, to ensure the tool evolves in alignment with their needs. We plan to conduct interviews and feedback sessions, live demonstrations of new features and support and onboarding for new users. 


## Quality Assurance

To ensure the quality, security and usability of all features developed in this milestone, we will continue carrying out our quality assurance process across both back- and front- end components. 


## Maintenance & Support

We are allocating resources for ongoing maintenance and support over a 12 month period following deployment. This includes monitoring performance and uptime, adapting the indexer to any future updates in Polkadot runtime and multisig logic, security and dependency patches, and operational support in case of bugs or system failures.

Maintenance will be handled by the core development team, with DevOps duties covered as needed during setup and ongoing support.

 

Unused funds will be returned to the treasury 12 months after beginning of operation, or alternatively carried over to the maintenance costs for the following year.


# Payment Terms and Budget Breakdown

We ask for payment in USDC. We cannot accept USDT since we are based in Europe and Tether does not meet the criteria for compliance with MiCa regulation.


<table>
  <tr>
   <td>Budget Table
   </td>
   <td>Cost in Euro
   </td>
   <td>Cost in USDC (1€ ~ 1.11 USDC on 13.05.2025)
   </td>
  </tr>
  <tr>
   <td>Development
   </td>
   <td><strong>€84,000</strong>
   </td>
   <td><strong>93,300 USDC</strong>
   </td>
  </tr>
  <tr>
   <td>Maintenance
   </td>
   <td><strong>€5,040</strong>
   </td>
   <td><strong>5,605 USDC</strong>
   </td>
  </tr>
  <tr>
   <td>Total
   </td>
   <td><strong>€89,040</strong>
   </td>
   <td><strong>98,905 USDC</strong>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td colspan="7" >Budget Breakdown
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Developer (Sr. & Jr.)
   </td>
   <td>QA
   </td>
   <td>UI/UX
   </td>
   <td>PO/Research
   </td>
   <td>Total
   </td>
   <td>Total
   </td>
  </tr>
  <tr>
   <td><em>Hourly Rate</em>
   </td>
   <td><em>€110</em>
   </td>
   <td><em>€80</em>
   </td>
   <td><em>€80</em>
   </td>
   <td><em>€100</em>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Indexer Implementation
   </td>
   <td><strong>480</strong>
   </td>
   <td><strong>160</strong>
   </td>
   <td><strong>24</strong>
   </td>
   <td><strong>40</strong>
   </td>
   <td><strong>704</strong>
   </td>
   <td><strong>€71,520</strong>
   </td>
  </tr>
  <tr>
   <td>UI Development
   </td>
   <td><strong>40</strong>
   </td>
   <td><strong>16</strong>
   </td>
   <td><strong>40</strong>
   </td>
   <td><strong>16</strong>
   </td>
   <td><strong>112</strong>
   </td>
   <td><strong>€10,480</strong>
   </td>
  </tr>
  <tr>
   <td>User research
   </td>
   <td><strong>0</strong>
   </td>
   <td><strong>0</strong>
   </td>
   <td><strong>0</strong>
   </td>
   <td><strong>20</strong>
   </td>
   <td><strong>20</strong>
   </td>
   <td><strong>€2,000</strong>
   </td>
  </tr>
  <tr>
   <td>Indexer Maintenance (1 year)
   </td>
   <td><strong>40</strong>
   </td>
   <td><strong>8</strong>
   </td>
   <td><strong>0</strong>
   </td>
   <td><strong>0</strong>
   </td>
   <td><strong>48</strong>
   </td>
   <td><strong>€5,040</strong>
   </td>
  </tr>
  <tr>
   <td>Total Hours
   </td>
   <td><strong>560</strong>
   </td>
   <td><strong>184</strong>
   </td>
   <td><strong>64</strong>
   </td>
   <td><strong>76</strong>
   </td>
   <td><strong>884</strong>
   </td>
   <td><strong>€89,040</strong>
   </td>
  </tr>
  <tr>
   <td>Cost
   </td>
   <td><strong>€61,600</strong>
   </td>
   <td><strong>€14,720</strong>
   </td>
   <td><strong>€5,120</strong>
   </td>
   <td><strong>€7,600</strong>
   </td>
   <td><strong>€89,040</strong>
   </td>
   <td><strong>€89,040</strong>
   </td>
  </tr>
</table>



# Roadmap for further development

Looking beyond the current milestone, we want to present a roadmap that reflects our vision for how the application can best evolve into a Bounty Hub, to meet the needs of the ecosystem and streamline the entire bounty lifecycle. 

The following features were initially presented in our [discussion](https://forum.polkadot.network/t/bounty-hub-discussion-vision/12469) on the forum.

The backend infrastructure described in the deliverables of this proposal will also be the groundwork for future features like analytics with bounties and child bounties indexing and information storage with remark indexing.

These features are presented as milestones in the order that we consider sensible, but depending on community feedback and necessity, they could be developed in any order.


### Milestone 2 - Decentralized File Storage System

Bounty activity takes place for the most part off-chain, with each bounty managing its process and documentation in its own way.

We propose using system remarks on-chain to store small but essential metadata, such as application links and curator contact information. This allows for a decentralized method of sourcing key details and making them accessible to users through the interface. Expanding the use of the indexer back-end described in this proposal to include remarks indexing, will make this feature easy to implement.

In addition, we propose to integrate a decentralized[ file storage solution](https://polkadot.subsquare.io/referenda/1315) to provide each bounty with a dedicated and auditable digital space where all documentation—applications, curator reviews, decisions, and updates—can be securely stored. It not only ensures transparency but also enhances accountability and trust within the ecosystem.

One potential for implementation is the [AssetDIDComm](https://polkadot.subsquare.io/referenda/1315) solution currently in development, proposed by Xcavate. We welcome suggestions and feedback for alternative ways to implement this feature.

![Curators](https://github.com/user-attachments/assets/c4602a3f-1fa2-4e6d-814e-2b2cf1d36cc5)

*Prototype sample of curator interface including docs and analytics buttons.*

### Milestone 3 - Analytics Suite

To improve transparency and accessibility, we want to introduce an analytics suite within Bounty Manager that will serve both curators and the wider community. Curators will be able to generate detailed financial reports, supporting their reporting obligations and enabling more informed decision-making.

The analytics features will include insights such as monthly Treasury spending, average expenditures over time, distribution of funds across beneficiaries and curators, frequency and volume of bounty top-ups, and other relevant financial metrics. These dashboards will also provide community members with a clear view of how public funds are being used, fostering greater transparency and engagement.

We welcome suggestions from both curators and the community regarding the types of insights and metrics they would find most useful for monitoring bounty performance and Treasury spending.


### Milestone 4 - RFP Tooling

As the likely direction the Polkadot treasury will follow in the future, with curators issuing RFPs to create child bounties, similar to how a national government issues and confirms tenders, we think Bounty Manager is the perfect place to integrate this functionality.

We intend to implement a set of built-in tools for creating RFPs, including templates that simplify their setup and encourage consistency. By tagging RFP child bounty titles in a standard way in the background, we can enable a dedicated section within the platform focused solely on open RFPs.

We welcome suggestions from both curators and the community regarding how best to shape and implement these features.

![RFPs](https://github.com/user-attachments/assets/90b161c9-bb2e-4790-9a1c-cc3f5618b477)

*Prototype sample of potential RFP section in Bounty Hub.*

# About Galaniprojects

Galaniprojects GmbH was established in 2006 and is situated in Berlin, Germany. We offer software development, project management, quality assurance and UI/UX design to clients across various industries, including Media & Publishing, Telecommunication, Automotive and Transport, working as implementors for the KILT Parachain and building Bounty Manager on Polkadot since 2024. 

Visit our website [here](https://galaniprojects.de/eng.html). 


# Additional Information

[Project Repository](https://github.com/galaniprojects/Polkadot-Bounty-Manager)

[Bounty Manager Website](https://bountymanager.io/curator-actions)

[Telegram Feedback Channel](https://t.me/bounty_manager_feedback)

[Email](mailto:bountymanager@galaniprojects.com)
