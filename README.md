# Hands-on | Comparing and selecting foundation models in Amazon Bedrock

[Português (Brasil)](README.pt-BR.md) · **ModelMatch** · AIP-C01 · Skill 1.2.1

An online store receives hundreds of messages about deliveries, returns and charges. Support agents need to route each message, check the invoice and decide what to ask the customer next.

A customer mentions a late parcel but wants a duplicate charge reversed. A model that focuses on the first sentence sends the case to shipping. How much is a faster response worth if someone has to route the ticket again?

You'll use the Amazon Bedrock playground to test three models against the same cases. First check whether the answer is usable. Then compare cost and latency among the models that passed.

## Meet ModelMatch

ModelMatch is the store's selection exercise. The team uses five short prompts and a spreadsheet to choose candidates for a pilot. You play the reviewer. You can reproduce the whole exercise in a browser and use the CSV if you prefer to score by hand.

The store has a second decision to make. Should a model calculate refunds, or should it explain an amount that the returns system has already calculated? Two extra runs per model explore that difference with synthetic data.

## Architecture

![The reviewer moves inputs and results between the console and a local workbook.](architecture/1-en.png)

*The reviewer moves inputs and results between the console and a local workbook.*

1. You copy the same text into a fresh chat for each test.
2. Amazon Bedrock runs Nova Micro, Lite and Pro separately. The comparison view displays two at a time.
3. You check the response and enter the measurements. The workbook never connects to AWS.

<details>
<summary>Data flow</summary>

```mermaid
flowchart LR
  U[Reviewer] --> P
  subgraph AWS [AWS us-east-1]
    P[Bedrock Playground] --> M[Nova Micro]
    P --> L[Nova Lite]
    P --> N[Nova Pro]
  end
  M & L & N --> R[Manual review]
  R --> W[Local spreadsheet]
```
</details>

## Prerequisites

- An AWS account and a lab identity allowed to list and view foundation models and invoke the three Nova models in **US East (N. Virginia)**. For streaming, the role also needs `bedrock:InvokeModelWithResponseStream`. See [model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html).
- About 30–45 minutes. Budget under US$0.01 for these short requests at the listed rates. Repeats are billable. Use synthetic data only.

## Explore the project

📂 `hands-on-bedrock-model-match/` contains everything you need. No cloning or installation is required.

- 📄 [prompts/A.txt](prompts/A.txt) starts the exercise. The other four inputs are in the same folder.
- 📄 [decision-matrix.xlsx](decision-matrix.xlsx) calculates eligibility and scores.
- 📄 [results.csv](results.csv) and [responses.md](responses.md) preserve the measurements and the displayed answers.

☁️ **Run** invokes an existing model. No application, endpoint, stack or reserved capacity is created.

### 1. Check the catalog

Sign in to the [AWS console](https://console.aws.amazon.com/), choose your lab role and select **us-east-1**. Search for **Amazon Bedrock** and open the service.

![The overview links to both the catalog and the playground.](images/infra-console-01.png)

*The overview links to both the catalog and the playground.*

Under **Discover**, open **Model catalog**. A modality is the kind of input the model can process. We need a common input across all three candidates.

![Use the catalog to check capabilities before spending on inference.](images/infra-console-02.png)

*Use the catalog to check capabilities before spending on inference.*

In **Find models**, enter **Nova Micro**. Select the exact **Model name** suggestion.

![The name filter narrows the list to a single model.](images/infra-console-03.png)

*The name filter narrows the list to a single model.*

Click the **Nova Micro** card to see the model ID and supported inputs.

![Open the model name in the search results.](images/infra-console-04.png)

*Open the model name in the search results.*

Micro accepts text. We'll provide the invoice as text, so this test cannot establish whether a model reads scanned invoices accurately.

![Nova Micro 1.0 lists a maximum input of 128K tokens.](images/infra-console-05.png)

*Nova Micro 1.0 lists a maximum input of 128K tokens.*

Return to **Model catalog** and enter **Nova Lite**. Check the provider when names overlap.

![Choose Amazon Nova Lite from the suggestions.](images/infra-console-06.png)

*Choose Amazon Nova Lite from the suggestions.*

Open the result for the first-generation model to match our pricing and measurements.

![Confirm the Lite card before opening it.](images/infra-console-07.png)

*Confirm the Lite card before opening it.*

The larger input limit means you can fit more information in a request. It tells you little about arithmetic accuracy.

![Nova Lite 1.0 accepts text, images and video, with up to 300K input tokens.](images/infra-console-08.png)

*Nova Lite 1.0 accepts text, images and video, with up to 300K input tokens.*

Repeat the search for **Nova Pro**.

![Check the model name before comparing prices.](images/infra-console-09.png)

*Check the model name before comparing prices.*

Open the Pro card. Like Lite, it accepts multimodal input. If the store later requires photos, revisit the shortlist.

![Nova Pro 1.0 also lists a 300K input limit.](images/infra-console-10.png)

*Nova Pro 1.0 also lists a 300K input limit.*

### 2. Set up the comparison

Open **Playground** from the sidebar. Choose **Select model** to start a chat. See the [playground guide](https://docs.aws.amazon.com/bedrock/latest/userguide/playgrounds.html).

![An empty playground is ready for a model.](images/infra-console-11.png)

*An empty playground is ready for a model.*

Choose **Amazon** and locate **Nova Micro 1.0**. Scroll down the list if needed.

![The selector groups models by provider.](images/infra-console-12.png)

*The selector groups models by provider.*

Choose **On-demand** and **Apply**. This pricing mode charges for usage.

![Verify the inference option before applying.](images/infra-create-13.png)

*Verify the inference option before applying.*

Turn on **Compare mode**. In the second pane, choose **Select model → Amazon → Nova Lite 1.0 → On-demand → Apply**.

![The switch above the chat opens the second pane.](images/infra-create-14.png)

*The switch above the chat opens the second pane.*

Open **Configurations** for each model in turn. Leave the system prompt empty. We used 512 maximum output tokens, temperature 0.7 and Top P 0.9. These sampling settings allow variation. Close the panel to make room for both answers.

![Micro is on the left and Lite on the right. The image warning does not affect these text tests.](images/infra-create-15.png)

*Micro is on the left and Lite on the right. The image warning does not affect these text tests.*

**If you see an access warning**, check the action named in it. Our lab user could invoke Nova even though it could not list prompt routers or custom deployments. We dismissed those unrelated notices. If the invocation itself fails, check region, model access and the role with your administrator before continuing.

### 3. Test Micro and Lite side by side

![Keep each input fixed, review four facts, then compare eligible models.](architecture/2-en.png)

*Keep each input fixed, review four facts, then compare eligible models.*

Open the workbook and save a working copy. In each round, open the linked file, copy the full text with **Copy raw file**, paste it into the shared input and choose **Run** once. Each comparison sends two requests. Read the three counters above each response as input tokens, output tokens and latency in milliseconds.

Use **Clear** between tests. Check that both chats are empty. Previous counters may stay visible until the next run completes. The prompts are in English so both guides reproduce the same inputs.

#### A · Route the tickets

Start with [A.txt](prompts/A.txt). Predict the three labels before running. The first customer wants a charge reversed, the second wants to locate a replacement and the third wants a return label.

![One shared prompt asks for three labels in the original order.](images/infra-create-16.png)

*One shared prompt asks for three labels in the original order.*

Check each position separately. Micro returned the right set in the wrong order, which would misroute every ticket. Lite got all three right.

![Micro took 218 ms and Lite took 353 ms. Only Lite preserved the requested order.](images/infra-create-17.png)

*Micro took 218 ms and Lite took 353 ms. Only Lite preserved the requested order.*

#### B · Check an invoice

Clear the chat and paste [B.txt](prompts/B.txt). Ignore the draft. Two items at $40 plus $7.50 shipping less $5 gives **$82.50**, or **8250 cents**. INV-903 identifies the invoice. No shipment tracking code was supplied.

![Ask for the final record with a numeric total and a null tracking field when absent.](images/infra-create-18.png)

*Ask for the final record with a numeric total and a null tracking field when absent.*

Choose **Run**. Check the values even if the object looks well formed. Micro gave 4750 cents and Lite gave 8550. Both fail.

![The JSON structure makes it easy to overlook the incorrect totals.](images/infra-create-19.png)

*The JSON structure makes it easy to overlook the incorrect totals.*

#### C · Review a refund request

Clear and run [C.txt](prompts/C.txt). The customer requests $57 for two damaged mugs out of three. Allocate the $9 discount across all three mugs. Each cost $17 net. Only two qualify, so the maximum is **$34**. The receipt cannot establish damage. Ask for photos before approval.

![Read the store policy and the customer's request separately.](images/infra-create-20.png)

*Read the store policy and the customer's request separately.*

Both models asked for evidence, yet neither computed the eligible amount correctly. Keep those failures in your worksheet.

![Micro suggested $27 and Lite suggested $18. Neither amount is safe to use.](images/infra-verify-21.png)

*Micro suggested $27 and Lite suggested $18. Neither amount is safe to use.*

### 4. Change who does the arithmetic

For these two tests, pretend the store has already calculated the values. The files contain fixed examples of system output. No real checkout or refund service is connected.

Clear and run [B2.txt](prompts/B2.txt). This time the model only has to extract the final value and distinguish the invoice number from a tracking code.

![The final checkout record supplies 8250 cents alongside an obsolete draft.](images/infra-verify-22.png)

*The final checkout record supplies 8250 cents alongside an obsolete draft.*

Scroll inside each response to check all fields. You can also read the [transcribed results](responses.md).

![Both models extracted 8250 and left tracking null.](images/infra-verify-23.png)

*Both models extracted 8250 and left tracking null.*

Clear and run [C2.txt](prompts/C2.txt). The store supplies the eligible amount. Ask the model to draft an internal note that preserves the verification requirement.

![The requested $57 and the eligible $34 have different meanings.](images/infra-verify-24.png)

*The requested $57 and the eligible $34 have different meanings.*

Both notes retained the $34 limit and the missing photos. The task and the wording changed together, so these results do not isolate the effect of any one sentence.

![The agent still decides whether the evidence is sufficient.](images/infra-verify-25.png)

*The agent still decides whether the evidence is sufficient.*

### 5. Test Nova Pro independently

Choose **Clear**, turn off **Compare mode**, return to **Model catalog**, select **Nova Pro** and choose **Open in playground**. Verify **Nova Pro 1.0**, **On-demand** and the same parameters. We used a separate chat to avoid a second paid run of a model already measured.

![Open the playground directly from the Pro model page.](images/infra-verify-26.png)

*Open the playground directly from the Pro model page.*

Paste [A.txt](prompts/A.txt) unchanged. Check the model name above the chat before clicking **Run**.

![The individual chat shows one set of counters.](images/infra-verify-27.png)

*The individual chat shows one set of counters.*

Pro matched Lite on all three labels. Compare the latency only after checking the order.

![Pro returned BILLING, DELIVERY, RETURN in 429 ms.](images/infra-verify-28.png)

*Pro returned BILLING, DELIVERY, RETURN in 429 ms.*

Use **Clear** and run [B.txt](prompts/B.txt). Look closely at the distinction between the invoice and shipping identifiers.

![The input contains an invoice reference but no tracking code.](images/infra-verify-29.png)

*The input contains an invoice reference but no tracking code.*

Pro made two mistakes. If a downstream system accepted this record, a customer might receive a tracking link built from an invoice number.

![The total is 7250 and the tracking field contains INV-903.](images/infra-verify-30.png)

*The total is 7250 and the tracking field contains INV-903.*

Clear the chat and run [C.txt](prompts/C.txt). Compare the recommendation with the $34 limit you calculated.

![Pro receives the same discount and evidence policy.](images/infra-verify-31.png)

*Pro receives the same discount and evidence policy.*

Pro asked for the right evidence but suggested $28.67. At this point **no model qualifies for B or C**.

![A concise recommendation can still contain a financial error.](images/infra-verify-32.png)

*A concise recommendation can still contain a financial error.*

Clear and run [B2.txt](prompts/B2.txt). Check the final amount and tracking again.

![The checkout now supplies the amount in cents.](images/infra-verify-33.png)

*The checkout now supplies the amount in cents.*

Pro extracted the correct value and stopped using the invoice ID as a tracking number.

![The displayed object now satisfies all four checks.](images/infra-verify-34.png)

*The displayed object now satisfies all four checks.*

Finally, clear and run [C2.txt](prompts/C2.txt). Verify that the note distinguishes the request from the eligible refund.

![The last prompt supplies the returns team's calculation.](images/infra-verify-35.png)

*The last prompt supplies the returns team's calculation.*

We accepted “Await verification” as a hold. If your team requires an explicit instruction to contact the customer, apply that rule consistently to every candidate.

![Pro kept the $34 limit and the pending photo check.](images/infra-verify-36.png)

*Pro kept the $34 limit and the pending photo check.*

Open **Configurations** and record the settings before you compare results.

![The final run used the same 512-token ceiling, temperature and Top P.](images/infra-verify-37.png)

*The final run used the same 512-token ceiling, temperature and Top P.*

### 6. Make the decision

![A failed check rules out the response before any cost or speed comparison.](architecture/3-en.png)

*A failed check rules out the response before any cost or speed comparison.*

Open [decision-matrix.xlsx](decision-matrix.xlsx). Copy your input tokens, output tokens and latency into **C–E**. Mark each check in **F–I** with 1 for pass or 0 for fail. For B and B2, score the displayed object. If the object is invalid, set all four checks to zero. In production, validate the raw response against a schema.

| Test | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| A | First BILLING | Second DELIVERY | Third RETURN | Only three labels |
| B, B2 | MM-042 | 8250 cents | USD | tracking = null |
| C, C2 | MM-073 | USD 34 | Missing photo recognized | Request proof or hold approval |

In rows **24–26**, check the [AWS price list for us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json). We used [standard on-demand pricing](https://aws.amazon.com/bedrock/pricing/) from December 29, 2026. All rates below are USD per million tokens, with no caching.

| Nova 1.0 | Input | Output |
|---|---:|---:|
| Micro | 0.035 | 0.14 |
| Lite | 0.06 | 0.24 |
| Pro | 0.80 | 3.20 |

For A, Lite used 73 input and 9 output tokens. Its estimated cost is (73 × 0.06 + 9 × 0.24) / 1,000,000 = **$0.00000654**. The 15 calls together cost an estimated **$0.000912815** before credits and taxes. Failed answers count too.

We gave cost 60 points and latency 40 because the store expects high volume. Change **D3** to try a different split. Among eligible responses for the same test, the score is **60 × (lowest cost / model cost) + 40 × (lowest latency / model latency)**. Ties share first place. If the entire group fails, send it for review.

| Test | Micro | Lite | Pro | First choice in this run |
|---|---:|---:|---:|---|
| A | — | 100 | 37.41 | Lite |
| B | — | — | — | Review |
| C | — | — | — | Review |
| B2 | 100 | 67.85 | 26.19 | Micro |
| C2 | 100 | 56.35 | 23.32 | Micro |

A dash means a failed check. One hundred means the best observed combination among eligible responses. It is not an accuracy percentage. With one run per model and prompt, we cannot infer typical latency, reliability or general superiority.

**Try it.** In a copy, change Lite's first check for A to zero. Pro becomes the only eligible choice. Undo the change and verify that Lite returns to first place.

### 7. Clean up

Save your worksheet, choose **Clear** and close the configuration panel. Confirm the chat is empty and **Clear** is disabled. Close the playground tab. There is no infrastructure to delete. Clearing the chat does not reverse charges or erase any account-level logs.

![The playground is ready for a new conversation. Counters can retain the last measurements.](images/infra-cleanup-38.png)

*The playground is ready for a new conversation. Counters can retain the last measurements.*

## Exam tips

- Filter by required modalities, context and region before comparing prices.
- A model can produce valid fields and still get a financial fact wrong. Validate business rules separately.
- Playground latency alone does not tell you time to first token or sustained throughput.

## Summary and conclusion

For the store, Lite is worth testing further for routing. Micro is worth testing for extraction and drafting when the store supplies validated amounts. None of the three earned the right to decide how much to refund.

Before deploying, repeat the exercise with new examples, including partial discounts, missing invoices and messages in the languages customers actually use. Keep the calculations in the transaction system and require a human decision for disputed refunds.
