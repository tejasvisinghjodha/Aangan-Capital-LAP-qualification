# Aangan Capital – Loan Against Property Voice Agent

## Project Overview

This project focuses on designing and testing an AI-powered voice agent for Aangan Capital's Loan Against Property (LAP) offering.

The agent is designed to contact existing customers, explain the loan offer of up to ₹75 lakh, collect preliminary eligibility information, and route suitable customers to a senior loan expert.

The main objective is to make the initial customer interaction simple, natural, and efficient while ensuring that the agent follows the defined eligibility and conversation rules.

## Platform Used

**Bolna AI**

Bolna is used to configure and test the voice agent, manage its system prompt, and conduct simulated customer conversations.

## What the Agent Does

The agent follows a structured conversation:

1. Greets the customer and confirms their identity.
2. Explains the Loan Against Property offer.
3. Collects seven preliminary eligibility details.
4. Handles customer questions and requests for clarification.
5. Identifies customers who do not meet the stated requirements.
6. Routes existing property-loan customers to a loan-transfer specialist.
7. Passes qualified customers to a senior loan expert.

## Eligibility Information Collected

The agent collects the following seven details:

- Property type.
- Property ownership.
- Availability of original property documents.
- Required loan amount.
- Occupation and income source.
- Approximate property market value.
- Preferred loan repayment tenure.

## Repository Structure

- `prompts/`: Contains the different versions of the system prompt.
- `testing/`: Contains test scenarios and the testing log.
- `notes.md`: Explains the design decisions, assumptions, and improvements made during development.

## Prompt Development

The prompt was developed iteratively. The first version established the main conversation flow and eligibility rules. Later revisions focused on improving natural conversation, handling interruptions, avoiding repeated questions, and making the agent respond more appropriately to different customer situations.

## Testing

The agent is tested using different customer scenarios, including eligible customers, disqualified customers, existing property loans, unclear responses, callback requests, and corrections to previously provided information.

Test results are recorded in `testing/test_log.md`.

## Important Note

This is a preliminary lead-screening assistant. It does not approve loans or guarantee eligibility or disbursement. Final decisions and loan terms are handled by the appropriate human loan expert.
