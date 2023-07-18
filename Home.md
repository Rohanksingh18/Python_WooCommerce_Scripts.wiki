Welcome to the Python_WooCommerce_Scripts wiki!

# WooCommerce Product Deletion Script Wiki

Welcome to the WooCommerce Product Deletion Script Wiki! This wiki serves as a central repository for documentation, project information, and collaboration related to the WooCommerce Product Deletion Script.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Prerequisites](#prerequisites)
3. [Setup](#setup)
4. [Usage](#usage)
5. [Notes](#notes)
6. [Acknowledgments](#acknowledgments)

## Project Overview

The WooCommerce Product Deletion Script is a Python script that automates the deletion of products from a WooCommerce store that do not have any associated images. It utilizes the WooCommerce API to interact with the store and perform the deletion process. This script provides a convenient way to manage and clean up your WooCommerce product catalog.

## Prerequisites

Before using the WooCommerce Product Deletion Script, ensure that the following prerequisites are met:

- Python 3.6 or above is installed.
- The woocommerce library is installed. You can install it via `pip install woocommerce`.

## Setup

To set up the WooCommerce Product Deletion Script, follow these steps:

1. Clone the repository or download the script file.
2. Install the required dependencies by running the following command: `pip install woocommerce`.
3. Set up the necessary environment variables for the WooCommerce API credentials:
   - `WOO_URL`: The URL of your WooCommerce store.
   - `WOO_KEY`: The consumer key for the WooCommerce API.
   - `WOO_SECRET`: The consumer secret for the WooCommerce API.
   You can either set these variables directly in your environment or create a `.env` file in the script's directory and define them there.
4. Adjust the pagination parameters in the script if needed. The default `per_page` value is set to 10, but you can modify it based on your requirements.

## Usage

To use the WooCommerce Product Deletion Script, follow these steps:

1. Open a terminal or command prompt and navigate to the directory where the script is located.
2. Run the script using the following command: `python delete_products_without_images.py`.
3. The script will connect to your WooCommerce store using the provided credentials and delete products that do not have any associated images.
4. Once the script finishes, it will display a summary of the deletion process, including the total number of products, deleted products, and remaining products.

## Notes

Here are some important notes regarding the WooCommerce Product Deletion Script:

- This script assumes that you have already set up a WooCommerce store and have the necessary API credentials to connect to it.
- The script utilizes pagination to retrieve all products from the WooCommerce API, ensuring that no products are left out during the deletion process.
- It is recommended to test this script on a development or staging environment before running it on a production store. Always perform backups and exercise caution when deleting products.

## Acknowledgments

This script utilizes the woocommerce library for Python, which simplifies the interaction with the WooCommerce API. We acknowledge the creators and contributors of the woocommerce library for their valuable work.

Feel free to update and expand the wiki pages to provide comprehensive documentation and project information. Collaboration is encouraged, so please contribute and help improve the wiki for the benefit of all project stakeholders.

Happy documenting and collaborating!
