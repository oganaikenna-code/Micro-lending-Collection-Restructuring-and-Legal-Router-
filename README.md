# Micro-Lending Collection, Restructuring & Legal Router

An automated loan recovery workflow designed to help micro-lending institutions manage delinquent accounts, assess customer risk, and route customers to the appropriate recovery channel.

## 🚀 Project Overview

This system retrieves delinquent loan accounts from a Supabase database and processes each account based on its risk level.

The workflow uses customer payment information, days past due, payment history, sentiment, and other factors to determine the appropriate recovery action.

### Workflow

![Micro-Lending Collection Workflow](./Micro-lending%20Collection.PNG)

## 🔄 How It Works

1. **Retrieve Delinquent Accounts**
   - Customer loan records are retrieved from Supabase.

2. **Risk & Sentiment Analysis**
   - Customer information and payment history are analyzed.
   - Accounts are classified into different risk tiers.

3. **Automated Communication**
   
   - 🟢 **Low Risk:** SMS reminder using Twilio.
   - 🟡 **Medium Risk:** WhatsApp message using WhatsApp Cloud API.
   - 🔴 **High Risk:** Email communication using Gmail.

4. **Loan Restructuring**
   - Customers experiencing genuine repayment difficulties can be offered a restructuring option.

5. **Legal Routing**
   - Hostile or highly problematic cases are routed for legal review.

6. **Logging & Database Update**
   - Actions taken by the workflow are logged.
   - Customer account status is updated in Supabase.

## 🛠️ Technologies Used

- n8n – Workflow automation
- Supabase / PostgreSQL – Customer and loan database
- Google Gemini – Risk and sentiment analysis
- Twilio – SMS communication
- WhatsApp Cloud API – WhatsApp communication
- Gmail – Email communication
- JavaScript – Data processing and workflow logic

## 🎯 Key Features

- Automated delinquency detection
- AI-powered risk and sentiment analysis
- Risk-based communication routing
- Automated loan restructuring
- Legal escalation routing
- Customer interaction history
- Database logging and account updates

## 💡 Business Value

The workflow reduces manual loan recovery processes by automating repetitive tasks and ensuring that customers receive different levels of intervention based on their individual circumstances.

It also provides a structured escalation path from simple reminders to restructuring and, where necessary, legal review.

## 👨‍💻 Project Focus

This project demonstrates practical experience in:

- AI automation
- Workflow design
- API integration
- Database automation
- Customer communication automation
- Business process automation
- Risk-based decision making
