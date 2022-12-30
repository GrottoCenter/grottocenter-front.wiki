The Grottocenter Front App is deployed on production using Azure static Web Apps.

# How to deploy to production
Merge your branch to `develop`, and it will automatically be deployed to the Azure Static Web Apps using Github Actions.

TODO : Change the deployment trigger to be on `master` commit instead of `develop`.

# Setup
Deployment process inspired by https://docs.microsoft.com/fr-fr/azure/static-web-apps/get-started-cli?tabs=react

- install azure CLI -> https://docs.microsoft.com/fr-fr/cli/azure/install-azure-cli

# Staging Deployment

A Github action will also automatically deploy up to 3 Pull Request of the Grottocenter front on Azure Static Web Apps.