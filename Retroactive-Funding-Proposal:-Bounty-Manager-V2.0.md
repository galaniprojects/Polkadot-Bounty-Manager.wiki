# **Retroactive Funding Proposal: Bounty Manager V2.0**

**Proponent:** galaniprojects GmbH

**Proponent:** *143A8aK5Sdiyw8eHMbGKRWz1VdKg75BG2SRVXTFwyHjuujCE*

**Date:** 20/03/2024

**Requested Funding:** 64,368 USDC (59,600€, 1€ ~ 1.08 USDC on 20/03/2024)

**Short description:** This is a retroactive funding proposal for development of the second version of Bounty Manager. \
It includes development of a bounties platform interface, additions and improvements to existing functionalities and a comprehensive visual update and overhaul. 

**Website:** [https://bountymanager.io](https://bountymanager.io)

**Project Category/Type:** Software Development

**Contact:** [bountymanager@galaniprojects.com](mailto:bountymanager@galaniprojects.com)




# Context

This retroactive proposal outlines the work completed and features introduced in [Bounty Manager v2.0](https://bountymanager.io/curator-actions), a tool designed to streamline bounty curation processes. In this second version of the Bounty Manager, users have access to a single platform that consolidates all bounty information in one convenient location.

Curators benefit from enhanced automation features and quality-of-life improvements, simplifying their workflow and improving productivity.


# About Galaniprojects

Galaniprojects GmbH was established in 2006 and is situated in Berlin, Germany. \
We offer software development, project management, quality assurance and UI/UX design to clients across various industries, including Media & Publishing, Telecommunication, Automotive and Transport, as well as working as implementors on various projects for the KILT Parachain.

Visit our website [here](https://galaniprojects.de/eng.html).  


# Bounty Manager v2.0 Deliverables

In the scope of this proposal, our purpose was to broaden the target audience of the tool to users other than curators and create a concentrated platform for Polkadot bounties.


Following feedback from curators, we further improved the user experience, implementing quality of life improvements and additions.

At the time of upload of this proposal, we are requesting retroactive funding as the work for the following features has already been implemented and released to the live version of the product as of March 20th. 

Our decision to implement these features upfront reflects our commitment to delivering a high-quality product with an excellent user experience and meaningful utility for the community. This approach was shaped by feedback on our earlier proposal from December, which was not confirmed by the community due to concerns about the increased cost of Milestone 2, driven by the inclusion of additional, previously unspecified features.


## Public Bounty View

As outlined in our initial proposal, we have expanded the curator-specific UI to include a dedicated view for all Polkadot users. This allows anyone to browse bounties, review past activities, and gain insight into how treasury funds are allocated.


![Screenshot 2025-03-20 at 16 21 27](https://github.com/user-attachments/assets/aa5d8a3d-0f53-45fa-b369-68878090871e)




By broadening access beyond curators, we aim to foster greater engagement, transparency, and understanding of the initiatives funded by the treasury. Users can explore bounties presented as cards, offering a clear and structured overview. Selecting a bounty reveals more in-depth information, such as the curator multisig structure, past payouts and their recipients and external links to relevant Polkadot social platforms.


    
![Screenshot 2025-03-19 at 17 36 01](https://github.com/user-attachments/assets/3971f5d1-735b-4168-9892-a5171400618d)




We believe it is essential for the community to have a clear and accessible understanding of which teams and DAOs are utilizing bounties and how these funding structures operate. To enhance accessibility, we are simplifying complex terminology to make the information more digestible for a wider audience. Previously executed payouts are displayed as cards, each containing detailed breakdowns and direct links to relevant sources.

Maintaining our commitment to usability, we have developed the UI with a responsive, mobile-first design, ensuring a seamless experience on phone browsers.


                    
![Screenshot 2025-03-19 at 17 39 53](https://github.com/user-attachments/assets/0af60b03-6fe7-48d8-9616-b973b62b71d7)



In the future we hope to further expand transparency to the community by including a comprehensive financial analytics suite, to easily generate reports and understand spending. 

[*See Financial Analytics Dashboards below*](#Financial-Analytics-Dashboards)

## Improvements and Additions

Reaffirming our commitment to delivering a high-quality product with an exceptional user experience, we implemented additional features and enhancements that were not outlined in the original Milestone 1 proposal. These improvements were driven by user feedback and new ideas that emerged during development.

We consider these features integral to the initial version of the software and developed them as supplementary additions beyond the scope of the original proposal.


### Functionality Improvements

We have introduced numerous enhancements and additions to curator operations, improving efficiency, flexibility, and usability. These include: \
These include:



* **Batch Payouts in a Single Transaction** – Enables curators to process multiple payouts in one transaction, streamlining workflows and reducing the number of required multisig signatures.


<details style="margin-left: 20px;">
  <summary>Click to Show Image</summary>


![Mar-20-2025 15-16-36](https://github.com/user-attachments/assets/f416dacf-c941-4f1d-9502-b211b83fc432)



</details> 





* **Automated Salary Payout Template** – Simplifies salary distribution by enabling either individual or bulk payments to all curators. Each payout is automatically labeled with a predefined title alongside the curator’s username. We can envision custom template options to be included in future versions of the software. We welcome community feedback and ideas on possibilities. 

<details style="margin-left: 20px;">
  <summary>Click to Show Image</summary>

![Mar-20-2025 15-00-27](https://github.com/user-attachments/assets/d68fb84b-a906-4a2b-aa21-3024467f6988)


</details>




* **Optional Extend Bounty Toggle** – Allows curators to extend the bounty deadline with each payout, preventing accidental overruns due to missed extensions.

<details style="margin-left: 20px;">
  <summary>Click to Show Image</summary>

![Mar-20-2025 15-10-16](https://github.com/user-attachments/assets/ccdd1546-db5f-4248-a9ef-1d477817e517)

</details>



* **Optional Payout Claim Toggle** – Allows curators to initiate payouts in a single call while leaving the final claim process to the beneficiary.  \
Claiming can be easily completed via the newly developed public view on Bounty Manager!
* **[Mimir](https://x.com/Mimir_global/status/1894198685338407285) integration** -Enhances flexibility by introducing an additional multisig wallet management option, allowing users to log in with their preferred tool.
* **Support for Additional Networks** – Initially launched with Paseo Network integration for testing and public access to bounty functionalities beyond curators. Future expansions will include Kusama and other parachains implementing the bounties pallet.


* **Personal Wallet Login** – Leveraging new PAPI SDK capabilities, users can now log-in and start transactions directly with their private wallets as members of the curator multisig, eliminating the need for external management tools.
* **Comprehensive User Manual** – Detailed documentation covering all tool features, ensuring accessibility and ease of use for all users.


### UI Overhaul

Based on community feedback, we have redesigned the UI to be more refined and user-friendly, enhancing both aesthetics and functionality. The layout has been further simplified with a responsive, two-column design, ensuring elements adapt seamlessly to different screen sizes. All cards and dialog boxes have been optimized for ease of use across various display types.

Drawing inspiration from modern software design standards, we have created a streamlined and intuitive interface that improves user flow and overall experience.

Dark mode is also coming along soon!


![Screenshot 2025-03-17 at 11 37 56](https://github.com/user-attachments/assets/20e8ee25-c0c1-40b1-a2f2-8d83a22c8876)



### Bounty Manager v2.0 Items


<table>
  <tr>
   <td><strong>Feature</strong>
   </td>
   <td><strong>Status</strong>
   </td>
  </tr>
  <tr>
   <td>Public Bounties View
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>Automated Salary Payouts
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>Option Toggles on Transactions
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>Mimir Integration
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>Signer Update
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>UI Overhaul
   </td>
   <td>Done
   </td>
  </tr>
  <tr>
   <td>Additional Network Support
   </td>
   <td>In progress
   </td>
  </tr>
  <tr>
   <td>Dark Mode
   </td>
   <td>In progress
   </td>
  </tr>
</table>



# Payment terms and Budget Breakdown

We ask for payment in USDC. We cannot accept USDT since we are based in Europe and Tether does not meet the criteria for compliance with MiCa regulation.


<table>
  <tr>
   <td>Budget Table
   </td>
   <td>Cost in €
   </td>
   <td>Cost In USDC (1€ = 1.08 USDC on 20.03.2025)
   </td>
  </tr>
  <tr>
   <td>Public Bounty View
   </td>
   <td>59,600€
   </td>
   <td>64,368 USDC
   </td>
  </tr>
  <tr>
   <td>Functionality Improvements
   </td>
   <td>No additional cost 
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>UI Overhaul
   </td>
   <td>No additional cost
   </td>
   <td>
   </td>
  </tr>
</table>

[Detailed budget breakdown](https://docs.google.com/spreadsheets/d/1Hg-N5oEVtWvZvpkc5LRVsqbGh7TQnYroTVVPZinfdMc/edit?gid=0#gid=0)

# Bounty Manager v1 Deliverables

Galani Projects successfully completed the deliverables outlined in our [initial proposal](https://polkadot.subsquare.io/referenda/911), launching the [product](https://bountymanager.io/curator-actions) on November 6th.

Our goal with the first iteration was to develop an intuitive and user-friendly tool that abstracts the complexity of executing extrinsics through developer tools.


#### Curator UI

The beta release introduced a curator-focused UI, designed with a serverless architecture that sources and displays data directly from the blockchain. For off-chain information, such as claimed bounties and multisig structures, we leveraged [Opensquare’s indexing](https://github.com/opensquare-network/statescan-v2) services.

We streamlined curator functionalities by reducing all extrinsics within the bounties and child bounties pallets to simple two-click actions. Input forms require only essential information, displayed conditionally based on the status of a child bounty and the logged-in user.

Additionally, we introduced a simplified bounty setup workflow, allowing users to create a bounty and its corresponding referenda with just a few clicks.


#### Responsive Design

The UI was built with a mobile-first, responsive design, ensuring seamless usability across mobile browsers and future compatibility with wallet integrations.


#### Supported Wallets

For ease of use, we integrated the Multix wallet provider for multisig transaction management. We also prepared the groundwork for future integrations with Nova, Talisman, and Polkadot.js wallets, ensuring compatibility once they support multisig functionality.


#### Sub0 Presentation

You can see our presentation of the first milestone at Sub0 Reset 2024 in this [video](https://www.youtube.com/watch?v=PLM574Ejmw4).


# Ecosystem Fit


### Bounties 

Bounties represent a significant portion of the Polkadot Treasury, serving as a budgeting mechanism where subject matter experts, appointed as curators by the community, oversee fund distribution.

Bounty Manager enhances accessibility by offering:



* A **streamlined interface for curators**, eliminating redundant information and requiring minimal blockchain-specific knowledge. Transactions are simplified into user-friendly buttons and input forms.
* A **reference point platform for users**, enabling easy browsing of active and past bounties, curator information, and the ability to initiate new bounty proposals.

As the Polkadot ecosystem expands and bounties play an increasingly critical role in treasury management, having a platform with a Web2-like UX will be essential for onboarding new subject matter experts efficiently.


### Polkadot Technical Showcase

Bounty Manager serves as a demonstration of serverless dApp development on Polkadot, leveraging existing tools and ecosystem infrastructure to deliver a fast, low-maintenance application.

Key technical highlights:


* **Serverless Architecture** – Ensuring speed of development and minimal upkeep.
* **Mobile-First, Responsive Design** – Optimized for accessibility across all devices.
* **Built with Svelte** – A lightweight framework that reduces overhead compared to alternatives like React, enabling a more efficient development process for responsive dApps.

We are also committed to **supporting and documenting** the use of **PAPI SDKs with Svelte**, providing guidance for other teams in the ecosystem interested in building similar applications.


# Future Roadmap

We believe our application serves as a strong foundation with significant potential to become an essential tool within the Polkadot ecosystem.

As the number of bounties continues to grow and their role in treasury management expands, we aim to further enhance the platform’s functionality. To support this, we are presenting a roadmap outlining the most impactful additions we envision for the future.

We highly value community input and welcome feedback and suggestions to help shape the platform’s development!


## All Inclusive Bounties App

Our goal is to create a seamless workflow where curator members can log in with a personal account and be able to create and see any pending multisig transactions requiring confirmation upon loading Bounty Manager. We aim to develop a solution where Bounty Manager serves as the single interface curators need, eliminating the need for external tools. As the bounty system grows and more subject matter experts take on curator roles, having a simple, intuitive, Web2-like experience will become increasingly essential. 


To achieve this, we plan to introduce a backend with an indexer, allowing us to match transaction preimages to their corresponding hashes on the blockchain and so remove the complexity of asking the user to share call data with the remaining signatories in a message or use an external tool to see and confirm pending transactions. This will lead to a straightforward login process and the elimination of the need to switch between multiple tools and wallets.

Additionally, we aim to fully abstract blockchain-specific terminology, presenting curators with familiar terms rather than technical Polkadot jargon. For example, replacing terms like *“child bounty”* with *“payout”* makes the platform more accessible, particularly for new curators onboarding from non-technical backgrounds. We see the bounty programme reaching non-crypto natives in the future. Making this switch before would allow them to reach a better understanding of what the bounty manager is doing.

We believe this approach will significantly improve usability and accessibility, ensuring that subject matter experts can efficiently manage bounties without requiring deep blockchain expertise.


## Financial Analytics Dashboards

In response to user requests, we plan to introduce a comprehensive analytics suite to assist curators in generating financial reports and improve transparency within the bounties system.  \
This feature will provide key insights, including:



* Spending over time (e.g., total spend per month)
* Average expenditure per time period
* Spend distribution (e.g., allocations to beneficiaries, curators, etc.)
* Bounty top-ups over time
* Other relevant financial metrics

Curators will be able to apply filters and customization options to generate tailored reports. These reports will be displayed in an interactive dashboard for easy review and seamless integration into financial documentation. Additionally, data will be exportable in CSV and other formats for further processing and analysis.



# Additional Information

[Project Repository](https://github.com/galaniprojects/Polkadot-Bounty-Manager)

[Bounty Manager Website](https://bountymanager.io/curator-actions)

[Telegram Feedback Channel](https://t.me/bounty_manager_feedback)

[Email](mailto:bountymanager@galaniprojects.com)


