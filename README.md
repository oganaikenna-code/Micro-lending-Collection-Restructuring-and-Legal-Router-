# AI-Powered Micro-Lending Collection, Restructuring & Legal Routing System

An AI-powered workflow automation system designed to help micro-lending businesses manage delinquent loan accounts through automated risk assessment, customer communication, restructuring, and escalation.

## 📌 Project Overview

This system retrieves delinquent loan accounts from a Supabase/PostgreSQL database and processes each account based on factors such as:

- Outstanding loan balance
- Days past due
- Payment history
- Previous customer interactions
- Customer sentiment

The workflow uses AI-assisted analysis to determine the appropriate recovery pathway for each account.

## 🔄 How It Works

```text
Supabase / PostgreSQL
        ↓
Retrieve Delinquent Accounts
        ↓
AI Risk & Sentiment Analysis
        ↓
Risk-Based Router
        ↓
┌────────────────┬──────────────────┬──────────────────┐
│ 🟢 LOW RISK    │ 🟡 MEDIUM RISK   │ 🔴 HIGH RISK     │
│                │                  │                  │
│ Twilio SMS     │ WhatsApp         │ Gmail            │
│ Collection     │ Restructuring    │ Escalation      │
│ Reminder       │ Communication    │ / Legal Review  │
└────────────────┴──────────────────┴──────────────────┘
        ↓
Log Execution
        ↓
Update Account Status
