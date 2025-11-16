# Automated Shop Order Form System

This repository contains the Make.com scenario blueprint for a simple, automated order management system powered by Google Forms.

## Summary

This automation is designed for small shops or businesses that use a Google Form to take customer orders. It eliminates manual work by automatically capturing order details, logging them into a central spreadsheet (your order book), and sending an immediate order confirmation email to the customer.

## Workflow

The scenario acts as a mini e-commerce backend, performing these steps for each new order:

1.  **Google Forms (Watch Responses):** The workflow is triggered the instant a customer submits their order through your Google Form.
2.  **Google Sheets (Add a Row):** The customer's order details (e.g., name, items ordered, address, contact info) are immediately saved as a new row in a Google Sheet. This sheet acts as your central order log.
3.  **Gmail (Send an email):** An automated email is sent out. This is typically configured to be an **Order Confirmation** sent to the customer's email address, thanking them for their purchase and summarizing their order details. You could also add a second Gmail module to notify yourself that a new order has come in.

## How to Use

To implement this order system for your own shop, follow these steps:

1.  Download the `.json` blueprint file from this repository.
2.  In your Make.com account, go to the **Scenarios** page.
3.  Click **"Create a new scenario"**.
4.  In the scenario editor, click the **`...`** (More) menu at the bottom and select **"Import Blueprint"**.
5.  Choose the downloaded `.json` file to import the workflow.
6.  **Important:** You must connect your own accounts and map your data:
    *   **Google Forms:** Connect your account and select the form you use for orders.
    *   **Google Sheets:** Connect your account and select the spreadsheet where you want to log orders. Map the form questions to the correct columns in your sheet.
    *   **Gmail:** Connect your email account. In the "To" field, map the customer's email address from the form. Customize the subject and body to create a professional order confirmation email.
