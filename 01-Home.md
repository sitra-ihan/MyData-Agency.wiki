# Table of contents
1. [Home](https://gitlab.shared.pub.tds.tieto.com/SovrinSandbox/project-hus/wikis/Home)
2. [Architecture](02-Architecture)
3. [P2P Verifiable credentials model](03-P2P-agent-communication-protocol-(DIDComm))
4. [Functionality overview](04-Functionality-overview)
5. [Security](05-Security)
6. Functionalities
   1. [Register/Login](06-Functionalities/01-Register-&-Login)
   2. [Create connection with an organisation](06-Functionalities/02-Create-Connection)
   3. [Register services](06-Functionalities/03-Register-services)
   4. [Issue consent](06-Functionalities/04-Issue-consent)
7. Installation
   1. [MyData Agency Install guide](07-Installation/01-MyData-Agency-Install-guide)
   1. [Enterprise Agent Install guide](07-Installation/02-Enterprise-Agent-Install-guide)
   1. [Identity Network Setup](07-Installation/03-Identity-Network-Setup)
   1. [Integration Guide](07-Installation/04-Integration-Guide)


# IHAN - Fair Data Economy
The creation of this codebase has been funded by and contributed into IHAN – Fair Data Economy. IHAN is a project by Sitra, the Finnish Innovation Fund, and aims to lay the foundation for fair data economy.
To create new tools, and enable fair exchange of personal data, IHAN funded two 'Digikunto' projects: 
- Finnish Olympic Committee: Top athlete data system
- Finnish Defence Forces: Life-long combat fitness

The projects enabled privacy-preserving, consent-based personal data exchange between a person using a wearable sensor, and an organisation (other than the sensor provider) wishing to retrieve and use the sensor data.

More on project IHAN & the projects: [https://www.sitra.fi/en/projects/ihan-pilot-projects/](https://www.sitra.fi/en/projects/ihan-pilot-projects/)


# MyData Agency solution overview
The MyData Agency solution is a distributed platform that gives the identity holder / individual capabilities to manage their own digital identity, control access to personal device data, manage consent and communicate with an organisation.

The solution is based on a P2P communication model that uses a distributed ledger network to secure the communication channel and verify the integrity of the shared information.

The solution uses **Hyperledger Aries agents** to enable blockchain-rooted, peer-to-peer interactions. It includes a shared cryptographic wallet, as well as a communications protocol for enabling the P2P interaction between identity holders.

The MyData Agency solution includes two types of agents: **a multi-tenant agency** enabling multiple individual users to set up their personal agents with wallets, and **enterprise agent** that an organisation uses to facilitate interactions with the individual agency users.

This wiki describes the MyData Agency solution, their setup protocols and what can be done with them.

![Agency-highlevel](uploads/3a88124fa35a63e0cba33f92f3ab168d/Agency-highlevel.png)

## Functionalities
The consenting solution demonstrates how an individual can give consented data access to a third party API. The current version gives the individual identity holder the following capabilities:
1. Subscribe to data services, like sensor APIs
2. Connect with organizations using the DIDComm protocol
3. Receive Authentication credentials from an authentication service
4. Issue a consent credential for fetching personal data from data services 
5. Revoke the previously issued credential

The organization's Agent does not have a user interface, instead it employs webhooks and APIs to control the workflows.


# Background & additional material
- [Free edX course on Indy, Aries & Ursa](https://www.edx.org/course/identity-in-hyperledger-aries-indy-and-ursa)
- [Hyperledger Aries project](https://wiki.hyperledger.org/display/ARIES/Hyperledger+Aries)
- [Aries Github](https://github.com/hyperledger/aries)
- [Introduction to agents](https://github.com/hyperledger/aries-rfcs/blob/master/concepts/0004-agents/README.md)
- [Aries developer guide](https://github.com/hyperledger/aries-cloudagent-python/tree/master/docs/GettingStartedAriesDev)