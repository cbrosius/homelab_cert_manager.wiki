# HomeLab Cert Manager
## Overview
HomeLab Cert Manager is a Go project designed to manage SSL/TLS certificates for your homelab environment. This tool can generate a HomeLab Root-Certificate and additional certificates for your homelab services like docker containers or devices.

All you need to do is import and trust the generated Root-Certificate once to your PC and generate a new certificate for each of your services.

These certificates can then be used to configure SSL for or replace the self-signed cert of your HomeLab services.

Then your internal sites show secure connections in all modern browsers.

## Features
* Internal Certificate Management: Generate and manage internal SSL/TLS certificates.
* Ease of Use: Simple configuration and operation.
* Dark/Light Mode: Toggle between dark and light themes.
* Search/Filter: Easily search and filter certificates in the table.
* Settings Page: Configure certificate defaults and other settings.

## Getting Started
* Using Docker
To use HomeLab Cert Manager, just download and install the Docker image from the GitHub repository:

`git clone https://github.com/cbrosius/homelab_cert_manager.git`

* Building Locally
As an alternative, you can clone the repository and compile the project by yourself locally:

## Usage

## FAQ
How do I change the default password?
To change the default password, go to the Settings page and use the "Change Password" form. Enter your old password, new password, and confirm the new password. Click "Change Password" to save the new password.

How do I switch between dark and light modes?
Click the theme switch icon in the top right corner of the navigation bar to toggle between dark and light modes.

How do I add DNS names and IP addresses for the Certificate Manager?
Go to the Settings page and use the "Certificate Manager Certificate Defaults" section to add DNS names and IP addresses. Click the "Add" button to add new entries.

How do I recreate the HomeLab Certificate Manager Certificate?
Go to the Settings page and use the "Recreate HomeLab Certificate Manager Certificate" button. Ensure that all required fields are filled in before clicking the button.

Where are the certificates stored?
All certificates are stored in the [data] directory within the application directory.

How do I download the Docker image?
You can download the Docker image from the GitHub repository using the following command:
`docker pull ghcr.io/cbrosius/homelab_cert_manager/homelab_cert_manager:latest`

How do I build the project locally?
Clone the repository and compile the project using the following commands:
`git clone https://github.com/cbrosius/homelab_cert_manager.git
cd homelab_cert_manager
go build -o homelab_cert_manager main.go
./homelab_cert_manager`
