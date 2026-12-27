# Hotel booking assistant on Microsoft Fabric

I built this to practice the full path from raw booking data to an assistant that answers questions about it. A pipeline cleans the data in Microsoft Fabric. A model deployed in Microsoft Foundry answers questions. Azure AI Search finds the right policy document. Everything the assistant says about the data is checked against the tables before it reaches the user.

## What it does

You ask a question in plain English. The assistant works out what kind of question it is, pulls the facts from the right place, writes a short answer, and checks that answer before showing it.

| Question type | Example | Where the answer comes from |
| --- | --- | --- |
| Metric | What was the cancellation rate at City Hotel in 2016? | Gold tables |
| Segment | Which segments cancel the most at City Hotel in 2016? | Gold segment table |
| Policy | What is the free cancellation window? | Azure AI Search over four policy documents |
| Out of scope | What was occupancy? Forecast next month. | A fixed refusal, no model call |

## Data

I used the Hotel Booking Demand dataset by Nuno Antonio, Ana de Almeida and Luis Nunes (2019), published in Data in Brief 22, pages 41 to 49, doi 10.1016/j.dib.2018.11.126, under CC BY 4.0. It covers a city hotel and a resort hotel from July 2015 to August 2017. The notebook downloads the CSV from a public copy in the tidytuesday repository.

The four policy documents in the search index are synthetic. I wrote them for this demo, and they are not real hotel policies.

## The pipeline

The first notebook, `notebooks/01_pipeline.ipynb`, moves the data through three layers.

1. **Bronze.** The raw CSV loaded as text, plus the load time and source file. 119,390 rows.
2. **Silver.** Typed and cleaned. 31,994 exact duplicate rows were removed and counted. 167 rows went to a separate rejected table with a reason attached: 166 had no guests and 1 had a negative daily rate. That leaves 87,229 clean rows.
3. **Gold.** Monthly metrics and segment cancellations for each hotel. 52 monthly rows, which is 26 months for 2 hotels.

Between silver and gold, six checks run and the notebook stops if any fail. They confirm that the row counts reconcile (bronze equals silver plus rejected plus duplicates), booking ids are unique, no key fields are empty, arrival dates fall inside the published range, no rate is negative, and only the two known hotels appear.

![Silver counts](docs/images/01-silver-counts.png)
![Six checks passing](docs/images/02-checks-pass.png)
![Gold table](docs/images/03-gold-table.png)

## The assistant

The second notebook, `notebooks/02_assistant.ipynb`, has five parts.

- **Router.** The model reads the question and returns a small plan: what type of question it is, which metric, which hotel and which months.
- **Tools.** Plain Python over the gold tables. Each tool checks who is asking before it reads any data. In the demo, `head_office` can see both hotels and `resort_gm` can see only the Resort Hotel.
- **Verifier.** Every number in a metric answer has to appear in the tool output or in the question. A policy answer has to cite a document that was actually retrieved, and any number in it has to appear in that document.
- **Retry and fallback.** If an answer fails verification, the model gets one more try. If it fails again, the assistant returns the tool's own output or the source text and skips the model's wording.
- **Fixed refusals.** Occupancy, RevPAR and forecasting questions get a set explanation before any model is called, because the data has no room inventory and I did not build forecasting.

![Three example questions](docs/images/05-ask-three-questions.png)
![Access check](docs/images/04-tool-access.png)

## How I tested it

I wrote a set of 16 questions and ran the assistant against them. The expected answers for the metric questions come from a separate pandas calculation on the silver table, so they do not depend on the code being tested. The set covers both users, an access denial, a segment question, two refusals, two policy questions, a date outside the data, and an unrelated question.

The first run passed 15 of 16. The question that failed asked how many rooms make a group booking and what deposit is needed. The router sent it to "refuse" when it should have gone to "policy". The assistant declined safely and did not make anything up, but it should have answered. I fixed it by listing the policy topics in the router prompt and setting the temperature to 0 so routing is repeatable. The second run passed 16 of 16 with no fallbacks.

![Golden set result](docs/images/06-golden-16.png)

I also tested the verifier directly. A test swaps in a fake model that invents a 99.9% cancellation rate and a 72 hour cancellation window. The verifier rejected both answers twice, and the assistant returned the real values instead: 29.2% from the table and 48 hours from the policy document.

![Verifier rejecting invented numbers](docs/images/07-verifier-proof.png)

## Stack

- Microsoft Fabric trial workspace, a lakehouse and PySpark notebooks
- Microsoft Foundry deployment of gpt-4.1-mini (Global Standard)
- Azure AI Search on the Free tier, using a keyword index of four documents

![Foundry deployment responding](docs/images/08-foundry-ready.png)

## Limits

- The data has no room inventory, so occupancy and RevPAR cannot be calculated. The assistant says so when asked.
- Revenue is estimated as daily rate times nights for stays that were not cancelled, and it is counted in the month of arrival.
- The verifier checks numbers and citations. It cannot tell whether a sentence is worded well or reads correctly.
- 16 questions is a small test set, and I adjusted the router after seeing one of them fail. It shows the system behaves as designed. It does not prove the system works on questions it has never seen.
- Search is keyword based, not vector based.
- There is no forecasting.
- I only ran it on a Fabric trial and a single Foundry deployment.

## Running it

1. Create a Fabric workspace on a trial capacity and a lakehouse called `hotel_lh`.
2. Import both notebooks and set `hotel_lh` as the default lakehouse for each.
3. Run `01_pipeline` from top to bottom.
4. In `02_assistant`, run the install cell, then the two password box cells and paste in your Foundry key and your Azure AI Search admin key. Fabric notebooks do not show a hidden `getpass` prompt, so the password boxes are how I entered keys without writing them into code.
5. Replace the endpoint placeholders with your own Foundry resource and search service, then run the remaining cells in order.

No keys are stored in the notebooks. I cleared the outputs and removed saved widget values before exporting them.
