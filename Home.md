Welcome to the CIAMDeveloperLearning wiki!

Signup for an account with the customer website and authenticate using the registered account or with a social identity provider like Google/ Facebook

The registration process uses OOB registration forms that is provided by IBM Verify SaaS. If the user will be using the social identities, they need not explicitly register and will be onboarded into Verify SaaS on successful authentication.

Overview:
The sample demonstrates how to protect a NodeJS application using IBM Verify SaaS and Passport library

# Prerequisites:
## Verify SaaS tenant. Register for a free trial tenant [here](https://www.ibm.com/account/reg/uk-en/signup?formid=urx-30041)

## NodeJS must be installed to run the code.

# Setup
##  Clone the repository 
Download the zip file to your local machine and unzip the same. Open a command prompt to install the project dependencies.

![image](https://user-images.githubusercontent.com/98080858/205842028-65d37821-38ac-4d75-8bcb-5b5a98792efa.png)

## Register a sample application IBM Security Verify SaaS
1. Login to your tenant and navigate to 'Applications'-->'Add Application'
2. Select 'Custom Application' and add
3. Provide the app URL as http://localhost:3000 and redirect URI as http://localhost:3000/oauth2/redirect
4. Select 'Authorization code' as the grant type and create the application

##  Update the tenant details under ...


# Code Execution


