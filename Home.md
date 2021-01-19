# Getting started ⚡️

* ▶️ [Getting Started (this page)](#pricing-getting-started)
* ⏬ [Deploy and Configure the Pricing Engine](Deploy-And-Configure-the-Pricing-Engine)

# Pricing Engine Preparation

## Container

The Pricing Engine is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own Pricing Engine Service](Deploy-And-Configure-the-Pricing-Engine)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/um-pricing-engine/releases) available on Docker Hub as [eoepca/um-pricing-engine:latest](https://hub.docker.com/r/eoepca/um-pricing-engine)

In this guide, we assume using a locally packaged Pricing Engine so we will refer to `um-pricing-engine:latest` as the docker image. Please substitute with your image tag.

## Pre-Requirements

The Pricing Engine service is a Platform-wide component that supports the Billing Service during the generation of billing reports, calculation of rates and prices for a list of items.

The Pricing Engine is a compliant service, but it is possible to provide configuration parameters pointing it towards:

* OIDC and UMA Endpoints (exposed by a Login Service), enabling authenticated and authorized access to a protected SCIM Endpoint. 
* SCIM Endpoints (exposed by a Login Service or End-User database component), enabling access to the End-User back-end of the Platform.

If you do not have these endpoints available, please follow the Login Service wiki to setup a dedicated instance.

> ⏭️ Next step: [Deploy and Configure the PDP](Deploy-And-Configure-the-PDP)

