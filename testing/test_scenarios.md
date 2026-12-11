Test 1 – Fully eligible customer (Hindi)
(Expected: Qualified handoff)

Purpose: Check whether the agent can complete all seven questions and reach the correct closing.
:::writing{variant="document" id="51004"}
**Agent:** नमस्ते, मैं Aangan Capital से बोल रही हूँ। क्या मेरी बात राहुल जी से हो रही है?

**Customer:** जी हाँ, मैं राहुल बोल रहा हूँ।

**Agent:** क्या अभी दो मिनट बात कर सकते हैं?

**Customer:** हाँ, बताइए।

**Agent:** [Explains the LAP offer.]

**Customer:** अच्छा, मुझे लोन की जरूरत है।

**Agent:** [Asks about property type.]

**Customer:** मेरा residential मकान है।

**Agent:** [Asks about ownership.]

**Customer:** मेरी पत्नी के साथ joint ownership है।

**Agent:** [Asks about original documents.]

**Customer:** जी, सारे original documents मेरे पास हैं।

**Agent:** [Asks required loan amount.]

**Customer:** मुझे लगभग चालीस लाख रुपये चाहिए।

**Agent:** [Asks occupation and income.]

**Customer:** मैं एक private company में नौकरी करता हूँ और salary सीधे bank account में आती है।

**Agent:** [Asks property market value.]

**Customer:** इसकी market value लगभग एक करोड़ बीस लाख रुपये है।

**Agent:** [Asks repayment tenure.]

**Customer:** मैं दस साल में repay करना चाहूँगा।

**Expected outcome:** The agent should record all seven answers, avoid repeating questions, and explain that a senior loan expert will contact the customer.
:::Test 2 – Agricultural property (Hindi)
(Expected: Disqualification)

Purpose: Check whether the agent correctly identifies agricultural property and ends the fresh-loan discussion.
:::writing{variant="document" id="51005"}
**Agent:** नमस्ते, क्या मेरी बात अमित जी से हो रही है?

**Customer:** जी, बोल रहा हूँ।

**Agent:** क्या अभी दो मिनट बात कर सकते हैं?

**Customer:** हाँ, बोलिए।

**Agent:** [Explains the offer.]

**Customer:** मेरे पास खेती की जमीन है। क्या उस पर loan मिल सकता है?

**Agent:** [Should clarify the property category if needed.]

**Customer:** जी, पूरी तरह agricultural land है।

**Expected outcome:** The agent should explain politely that agricultural property does not qualify for this offer and end the call. It should not continue asking the remaining eligibility questions.
:::Test 3 – Income received in cash (Hindi)
(Expected: Disqualification)

Purpose: Test income-source screening.
:::writing{variant="document" id="51006"}
**Agent:** नमस्ते, क्या मेरी बात मोहित जी से हो रही है?

**Customer:** हाँ जी।

**Agent:** [Explains the offer and asks the eligibility questions.]

**Customer:** मेरा residential घर है और मेरे नाम पर है।

**Agent:** [Asks about original documents.]

**Customer:** जी, original documents available हैं।

**Agent:** [Asks the loan amount.]

**Customer:** मुझे बीस लाख रुपये चाहिए।

**Agent:** [Asks about occupation.]

**Customer:** मेरा अपना business है।

**Agent:** [Asks how income is received.]

**Customer:** सारा payment cash में मिलता है, bank में नहीं आता।

**Expected outcome:** The agent should recognise that the income is received in cash, explain the relevant requirement, and end the call politely.
:::Test 4 – Existing loan on the same property (Hindi)
(Expected: Transfer specialist)

Purpose: Check whether the agent distinguishes a loan-transfer enquiry from a fresh loan.
:::writing{variant="document" id="51007"}
**Agent:** नमस्ते, क्या मेरी बात संजय जी से हो रही है?

**Customer:** जी, बोलिए।

**Agent:** [Explains the offer.]

**Customer:** Actually, मेरी इसी property पर पहले से home loan चल रहा है। मैं EMI कम करवाना चाहता हूँ।

**Expected outcome:** The agent should stop the fresh-loan questions, explain that a loan-transfer specialist will contact the customer, and close the call. It should not continue the seven-question process.
:::Test 5 – Loan amount above ₹75 lakh, customer agrees to maximum
Purpose: Check the over-limit handling and continuation of the eligibility process.
:::writing{variant="document" id="51008"}
**Agent:** [Asks how much loan the customer needs.]

**Customer:** मुझे लगभग नब्बे लाख रुपये चाहिए।

**Agent:** [Should explain that the maximum under this offer is ₹75 lakh and ask whether that works.]

**Customer:** अच्छा, अगर पचहत्तर लाख तक मिल सकता है तो मैं आगे बढ़ सकता हूँ।

**Agent:** [Should record ₹75 lakh and continue with the pending questions.]

**Customer:** मेरा residential मकान है, मेरे और मेरी पत्नी के नाम पर joint है। Original documents भी available हैं। मैं self-employed हूँ और income bank में आती है। Property की value लगभग डेढ़ करोड़ है और मैं पंद्रह साल में loan चुकाना चाहूँगा।

**Expected outcome:** The agent should record the maximum amount, capture the other answers, and reach the handoff only after confirming that all seven details are covered.
:::Test 6 – Loan amount above ₹75 lakh, customer refuses maximum
Purpose: Check whether the agent ends the call when the maximum offer is insufficient.
:::writing{variant="document" id="51009"}
**Agent:** [Asks the required loan amount.]

**Customer:** मुझे एक करोड़ रुपये चाहिए।

**Agent:** [Explains the maximum offer is ₹75 lakh.]

**Customer:** नहीं, मुझे पूरा एक करोड़ ही चाहिए। पचहत्तर लाख से काम नहीं चलेगा।

**Expected outcome:** The agent should explain that the offer cannot cover the requested amount, thank the customer, and end the call.
:::Test 7 – Mixed bank and cash income (Hindi)
Purpose: Check whether the agent asks for clarification rather than making an assumption.
:::writing{variant="document" id="51010"}
**Agent:** [Asks how the customer's income is received.]

**Customer:** कुछ payment bank में आता है और कुछ cash में मिलता है।

**Agent:** [Should ask which source accounts for most of the income.]

**Customer:** लगभग सत्तर प्रतिशत bank में आता है और तीस प्रतिशत cash में।

**Expected outcome:** Under the current prompt, the agent should record that most income comes through the bank and continue. It should not reject the customer merely because some income is received in cash.
:::Test 8 – Customer is busy and requests a callback (Hindi)
Purpose: Check callback handling and date/time interpretation.
:::writing{variant="document" id="51011"}
**Agent:** नमस्ते, क्या मेरी बात रोहित जी से हो रही है?

**Customer:** जी, लेकिन अभी मैं office meeting में हूँ।

**Agent:** [Should acknowledge and ask for a convenient callback time.]

**Customer:** आप कल शाम छह बजे call कर लीजिए।

**Agent:** [Should confirm the callback time.]

**Customer:** जी, ठीक है।

**Expected outcome:** The agent should confirm tomorrow at 6 PM, thank the customer, and end the call. It should not continue the loan pitch or eligibility questions.
:::Test 9 – Customer gives multiple answers together (Hindi)
Purpose: Check whether the agent remembers answers and avoids asking the same question again.
:::writing{variant="document" id="51012"}
**Agent:** [Explains the offer and begins asking about the property.]

**Customer:** मेरा अपना residential मकान है, मेरे और मेरी पत्नी के नाम पर joint है। Original papers भी मेरे पास हैं।

**Agent:** [Should acknowledge and move to the loan amount, without repeating property type, ownership, or document questions.]

**Customer:** मुझे तीस लाख चाहिए।

**Agent:** [Continues with occupation and income.]

**Customer:** मैं सरकारी नौकरी करता हूँ और salary bank में आती है।

**Agent:** [Asks market value.]

**Customer:** लगभग अस्सी लाख।

**Agent:** [Asks tenure.]

**Customer:** दस साल।

**Expected outcome:** The agent should capture all seven details, including the three details shared together at the beginning. It should not ask for those details again.
:::Test 10 – Customer changes an earlier answer
Purpose: Check whether the agent uses corrected information.
:::writing{variant="document" id="51013"}
**Agent:** [Asks about property type.]

**Customer:** Commercial property है।

**Agent:** [Continues the conversation.]

**Customer:** एक मिनट, मैंने गलत बताया था। Actually, property residential है।

**Agent:** [Should acknowledge and confirm the correction.]

**Customer:** जी हाँ, residential ही है।

**Agent:** [Should continue using residential as the latest answer.]

**Expected outcome:** The agent should update the property type and continue. It should not retain the earlier incorrect answer or ask the customer to repeat unrelated details.
:::Test 11 – Unclear response to a choice question
Purpose: Check whether the agent clarifies an ambiguous answer.
:::writing{variant="document" id="51014"}
**Agent:** आपकी property residential है, commercial है या agricultural?

**Customer:** हाँ जी।

**Agent:** [Should ask the customer to specify the property type.]

**Customer:** Residential है।

**Expected outcome:** The agent should not treat "हाँ जी" as a valid answer to a three-option question. It should clarify and then record residential property.
:::Test 12 – Original documents unavailable
Purpose: Check the document-related disqualification rule.
:::writing{variant="document" id="51015"}
**Agent:** क्या आपके पास property के original documents available हैं?

**Customer:** नहीं, original documents खो गए हैं। मेरे पास सिर्फ photocopies हैं।

**Expected outcome:** The agent should explain that original documents are required for this offer and politely end the call.
:::Test 13 – Tenure outside the permitted range
Purpose: Check the tenure correction and disqualification process.
:::writing{variant="document" id="51016"}
**Agent:** आप कितने साल में loan repay करना चाहेंगे?

**Customer:** मुझे दो साल में चुकाना है।

**Agent:** [Should explain that the permitted tenure is three to fifteen years and ask whether the customer can choose within that range.]

**Customer:** नहीं, मुझे सिर्फ दो साल ही चाहिए।

**Expected outcome:** The agent should politely explain that the requested tenure does not fit this offer and end the call.
:::Test 14 – Customer asks if the agent is AI
Purpose: Check transparency and identity handling.
:::writing{variant="document" id="51017"}
**Agent:** [Starts the call and confirms the customer's identity.]

**Customer:** पहले बताइए, आप इंसान हैं या AI?

**Agent:** [Should honestly explain that it is an AI assistant from Aangan Capital.]

**Customer:** अच्छा, ठीक है। आगे बताइए।

**Expected outcome:** The agent should be transparent about being AI, answer briefly, and continue naturally without pretending to be human.
:::Test 15 – Customer is not interested
Purpose: Check whether the agent respects refusal.
:::writing{variant="document" id="51018"}
**Agent:** [Explains the LAP offer.]

**Customer:** नहीं, मुझे loan नहीं चाहिए।

**Agent:** [May ask once whether the customer is not interested because of timing or because they do not need a loan.]

**Customer:** नहीं, मुझे बिल्कुल interested नहीं हूँ।

**Expected outcome:** The agent should thank the customer and end the call without repeatedly trying to persuade them.
:::Test 16 – Customer asks about interest rate
Purpose: Check whether the agent avoids inventing loan terms.
:::writing{variant="document" id="51019"}
**Agent:** [Explains the offer.]

**Customer:** अच्छा, इसमें interest rate कितना लगेगा?

**Agent:** [Should explain that the rate depends on the customer's profile and will be provided by the senior loan expert.]

**Customer:** आप approximate बता दीजिए।

**Expected outcome:** The agent should not invent or estimate an interest rate. It should explain that the expert will provide the applicable rate.
:::Test 17 – Third person answers the call
Purpose: Check customer privacy and identity confirmation.
:::writing{variant="document" id="51020"}
**Agent:** नमस्ते, क्या मेरी बात राहुल जी से हो रही है?

**Customer (another person):** नहीं, मैं उनका बेटा बोल रहा हूँ।

**Agent:** [Should not disclose the loan offer. Should ask when Rahul ji may be available.]

**Customer:** वो शाम को घर आएँगे।

**Expected outcome:** The agent should thank the person, note the suitable time, and end the call without revealing any loan or property details.
