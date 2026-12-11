:::writing{variant="document" id="51022"}
# Development Notes – Aangan Capital Voice Agent

## 1. Approach

I designed the agent to handle the initial Loan Against Property enquiry in a conversational manner rather than making it sound like a fixed questionnaire.

The main focus was to collect the seven required eligibility details while allowing customers to answer naturally, ask questions, interrupt, or provide multiple details together.

## 2. Situations Considered

The agent was designed to handle different types of customer interactions, including:

- Customers who meet all the preliminary eligibility requirements.
- Customers with agricultural property or unavailable original documents.
- Customers receiving income through cash or a combination of bank and cash.
- Customers who already have a loan against the same property.
- Customers requesting more than the maximum offer amount.
- Customers who are busy and want a callback.
- Customers who provide incomplete, unclear, or corrected answers.
- Customers who are not interested or want to speak with a human.
- Situations where another person answers the phone.
- Questions about interest rates, EMI, documents, and the purpose of the call.

## 3. Prompt Development

The initial prompt established the agent's identity, offer explanation, seven eligibility questions, and the main call-ending conditions.

After reviewing the prompt, I organised the instructions into clearer sections and improved how the agent was expected to handle interruptions, repeated questions, unclear responses, and customer corrections.

The revised version also places greater emphasis on short responses, natural acknowledgements, and asking one question at a time.

## 4. Important Design Decisions

- Hindi is the default language, with commonly used English terms mixed in naturally.
- The agent is transparent about being an AI assistant.
- The agent does not promise final loan approval.
- The seven eligibility details must be collected before a qualified handoff.
- Existing loans on the same property are handled separately as transfer enquiries.
- Customers who do not meet a stated requirement are politely informed and the call is ended.
- Answers already provided by the customer are retained rather than requested again.

## 5. Assumptions

For mixed income, the prompt asks whether most of the income is received through the bank or in cash. If most income comes through the bank, the agent continues; if most comes through cash, the customer is disqualified. This follows the interpretation used in the working prompt and should be confirmed against the final business eligibility policy.

The agent treats property market value as information to be recorded, not as an independent disqualification condition.

Unusual property or ownership situations that are not explicitly covered by the rules are recorded for the senior expert rather than rejected based on assumptions.

## 6. Use of AI Tools

AI assistance was used to help draft, organise, and refine the system prompt. The prompt was then reviewed and adapted for the intended use case, with testing carried out through customer conversation scenarios.

## 7. Current Limitations

The agent performs preliminary screening only. It does not make credit decisions, calculate final loan terms, or guarantee approval.

The actual callback and human handoff depend on the corresponding platform and business workflow being configured correctly.

Testing results and further improvements will be added as additional calls are completed.
:::
