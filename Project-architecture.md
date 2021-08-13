# Project architecture

This project consists of two core different components:
- Torrente, this present repository, that is the operational torrent desktop application;
- [Payfluxo](https://github.com/amazon-biobank/torrente-payment-service), a node.js repository that implements payment logic between peers and connects to a payment authority;

The architecture can be better visualized with the following image:

[image path for the project architecture]

## Comunication between modules

When user executes Torrente, an instance of Payfluxo is also started. Once Payfluxo starts, it'll start listening for a WebSocket connection over port 7933 from local Torrente. As soon Torrente is ready, it'll start connecting a WebSocket towards that port from Payfluxo. That connection is crucial to the application perform all the operations related to payment use cases (even authenticating).

## Hyperledger backend payment

This project is built with an architecture that permits an easy change of payment backend. For now, the project uses a federated blockchain from [Amazon Biobank] (https://github.com/amazon-biobank/biobank) in order to register funds freezing, funds redeem and so on.

## Understanding further

This Wiki will store more information about implementation such as how the project is organized, how it's built and etc.
