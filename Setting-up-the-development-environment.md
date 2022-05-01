Setting up a clean and logical development environment is laying out the basis for successfully building our application.

# Prerequisites
* Docker
* Visual Studio Code

# Instructions

## Setting up folder structure
The root folder will be named as the API's name. In our case we will create a Customer API and so our root folder will be named ```customer-api```
```
customer-api
|- Readme.md
```
On the root level we have the Readme.md that will provide the technical documentation of the API.

## Defining the OpenAPI
We first design the API first and then generate the FlaskAPI code from there. To help us in the design, first install the VS Code extension [OpenAPI (Swagger) Editor](https://marketplace.visualstudio.com/items?itemName=42Crunch.vscode-openapi). Once installed call the command **OpenAPI: Create new OpenAPI v3.0 file (YAML)**

<img width="574" alt="image" src="https://user-images.githubusercontent.com/4752846/166147925-43aa0a7a-cdc9-48c5-8f58-f5cbed55a473.png">

Adapt the new file by changing the title to ```Customer API```and by adding a path ```/customer```