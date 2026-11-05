<!-- loio935509de7ab5447b8d8863fa70b3b995 -->

# SAP-RPT-Decisions

For general information about the SAP-RPT model family, including key features, tabular in-context learning, deployment instructions, API usage, and response formats, see [SAP-RPT-1](sap-rpt-1-f128f5e.md) overview.



## Model Specifications


<table>
<tr>
<th valign="top">

Value

</th>
<th valign="top">

sap-rpt-decisions

</th>
</tr>
<tr>
<td valign="top">

Max Examples

</td>
<td valign="top">

2048

</td>
</tr>
<tr>
<td valign="top">

Max Questions

</td>
<td valign="top">

10

</td>
</tr>
<tr>
<td valign="top">

Max Named State Fields

</td>
<td valign="top">

99

</td>
</tr>
<tr>
<td valign="top">

Options / Levels per Question

</td>
<td valign="top">

255

</td>
</tr>
<tr>
<td valign="top">

Recommended Number of Examples

</td>
<td valign="top">

500-2000 <sup>1</sup>

</td>
</tr>
</table>

<sup>1</sup> Generic recommendations on the number of examples are derived from SAP's own experimentation and represent best-practice values that work well for many considered use cases, allowing for a balanced trade-off between prediction quality, model runtime and costs. Individual application scenarios may however achieve best outcomes at different settings or may work with fewer examples, also depending on the customer's individual requirements. For best results, SAP recommends own experimentation by the customer or implementation partner in the given application scenario setting with productive data.



## Decision API \(`/systemone`\)

The `/systemone` endpoint answers *decision* tasks. You can describe what to evaluate \(`state`\) and ask **one or more questions** about it, and the service returns a typed answer per question.

Because the model learns in context, it acts as a **few-shot learner**, not a zero-shot learner. You must pass a list of at least two few-shot **`examples`**: labeled cases, each shaped like `state` plus the known answers. The examples are what the model learns from, and `state` is the single case it answers for. More and better-matched examples give better answers. Examples may be sparse, asa field present in some examples and absent in others is treated as a missing value. All possible answers \(for example, choices or scores\) must be demonstrated in the input `examples`.

A request is built from three parts:

-   **`state`**: the single case to evaluate.
-   **`questions`**: one or more typed questions to answer about that `state`.
-   **`examples`**: labeled cases the model learns from.



## Limits

The following limits apply to a single Decision API request \(see also the table above\):

-   **Examples**: at least 2 are required and up to 2048 are accepted, with 500–2000 recommended for the best balance of quality, latency and cost.
-   **Questions**: up to 10 per request, each answered for the same `state`.
-   **Options or levels**: each `choice` option set and each `score` scale can have up to 255. Each option/level must appear in at least one provided example.
-   **State fields**: the number of named `state` fields plus the number of questions must stay within 100. A plain-string or array `state` counts as a single field, so in practice only large structured states approach this limit.

A single request evaluates exactly one `state`. To score many cases, send one request per `state`, reusing the same `examples`.



## **Request Payload**


<table>
<tr>
<th valign="top">

name

</th>
<th valign="top">

type

</th>
<th valign="top">

description

</th>
</tr>
<tr>
<td valign="top">

`state`

</td>
<td valign="top">

string / object / array

</td>
<td valign="top">

The thing to evaluate. A plain string, structured object \(named fields\), or array of text values \(for example, a chat log\).

</td>
</tr>
<tr>
<td valign="top">

`model`

</td>
<td valign="top">

string

</td>
<td valign="top">

Optional. The model name, included for consistency with other SAP-RPT endpoints. It has no effect on the result; the response reports the model that served the request.

</td>
</tr>
<tr>
<td valign="top">

`questions`

</td>
<td valign="top">

object

</td>
<td valign="top">

Map of question key to a typed question \(`noul`, `choice`, or `score`\). At least one is required.

</td>
</tr>
<tr>
<td valign="top">

`questions.*.type`

</td>
<td valign="top">

string

</td>
<td valign="top">

`"noul"`, `"choice"`, or `"score"`. For more information about the per type `criteria` shape, see the following *Question Types* information.

</td>
</tr>
<tr>
<td valign="top">

`questions.*.instructions`

</td>
<td valign="top">

string / object / array

</td>
<td valign="top">

Describes the decision to make. This frames the question, so phrase it precisely.

</td>
</tr>
<tr>
<td valign="top">

`questions.*.criteria`

</td>
<td valign="top">

object / array

</td>
<td valign="top">

Describes the possible answers. Its shape depends on `type`. For more information about the per type `criteria` shape, see the following *Question Types* information. Filling in the descriptions gives a more accurate answer.

</td>
</tr>
<tr>
<td valign="top">

`examples`

</td>
<td valign="top">

array

</td>
<td valign="top">

**Required; at least two.** Labeled few-shot cases. Each is `{"state": ..., "answers": {"<question key>": <known answer>}}`, with each example `state` shaped like the request `state` \(same fields\). An example need not answer every question. Every option/level/Boolean value you declare must appear as the answer in at least one example, asthe model can only predict labels it has seen in context.

</td>
</tr>
</table>



## Question types

Each question has a `type` that fixes the shape of its `criteria` \(in the request\) and of its answer \(in the response\). The three types:


<table>
<tr>
<th valign="top">

type

</th>
<th valign="top">

what it asks

</th>
<th valign="top">

answer fields

</th>
</tr>
<tr>
<td valign="top">

`noul`

</td>
<td valign="top">

a yes/no \(Boolean\) judgement

</td>
<td valign="top">

`noul`: probability the statement is true \(0 to 1\)

</td>
</tr>
<tr>
<td valign="top">

`choice`

</td>
<td valign="top">

pick one of several named options

</td>
<td valign="top">

`choice`

The following values are supported:

-   `probabilities`
-   `confidence`



</td>
</tr>
<tr>
<td valign="top">

`score`

</td>
<td valign="top">

rate on an ordered scale \(lowest first\)

</td>
<td valign="top">

`score` \(probability-weighted mean level\), `legend`, `probabilities`, `confidence`

</td>
</tr>
</table>

The subsections below cover the request side of each type \(its `criteria` and how to encode example answers\). For more information about the answer fields, see the **Response Payload** section below..



### `noul`: Boolean Judgement

A yes/no question. `criteria` is optional; when provided, it describes what each outcome means to sharpen the answer:

```
"is_negative": {
    "type": "noul",
    "instructions": "Is this review negative?",
    "criteria": { "true": "Expresses dissatisfaction", "false": "Neutral or positive" }
}

```

In `examples`, answer with a Boolean: `true` or `false`. Include at least one example of each outcome you expect the model to predict.



### `choice`: Pick one Option

Pick exactly one of several named options. `criteria` is a \{option: description\} map with at least two options:

```
"topic": {
    "type": "choice",
    "instructions": "Which topic does this review concern?",
    "criteria": {
        "Battery": "Charge, runtime or power issues",
        "Support": "Customer service and responsiveness",
        "Price": "Cost or value for money"
    }
}

```

In `examples`, answer with the selected option as a string, matching one of the `criteria` keys exactly. Every option must appear as the answer in at least one example.



### `score`: Rate on an Ordered Scale

Rate on an ordered scale. `criteria` is a list of level descriptions, **lowest first**, with at least two levels:

```
"satisfaction": {
    "type": "score",
    "instructions": "Rate the customer satisfaction.",
    "criteria": ["Very unhappy", "Unhappy", "Neutral", "Happy", "Very happy"]
}

```

In `examples`, answer with the **0-based index** of the level \(for example, `0` for the first/lowest level, `4` for the fifth\), not the level's text. Every level index must appear as the answer in at least one example.



## Response payload

The response holds an `answers` object keyed by the same question keys you sent. Each answer carries its question's `type` plus the fields for that type:


<table>
<tr>
<th valign="top">

field

</th>
<th valign="top">

present for

</th>
<th valign="top">

description

</th>
</tr>
<tr>
<td valign="top">

`noul`

</td>
<td valign="top">

`noul`

</td>
<td valign="top">

Probability the statement is true \(0 to 1\).

</td>
</tr>
<tr>
<td valign="top">

`choice`

</td>
<td valign="top">

`choice`

</td>
<td valign="top">

The selected option \(one of the `criteria` keys\).

</td>
</tr>
<tr>
<td valign="top">

`score`

</td>
<td valign="top">

`score`

</td>
<td valign="top">

Probability-weighted mean of the level indices. A value of `0.54` lies between levels `0` and `1`.

</td>
</tr>
<tr>
<td valign="top">

`legend`

</td>
<td valign="top">

`score`

</td>
<td valign="top">

Maps each level index \(as a string\) to its description, so you can turn `score` back into labels.

</td>
</tr>
<tr>
<td valign="top">

`probabilities`

</td>
<td valign="top">

`choice`, `score`

</td>
<td valign="top">

Distribution over the options \(`choice`\) or levels \(`score`\); sums to 1.

</td>
</tr>
<tr>
<td valign="top">

`confidence`

</td>
<td valign="top">

`choice`, `score`

</td>
<td valign="top">

How decisive the distribution is, on a 0 to 1 scale.

</td>
</tr>
</table>



### `noul`

A `noul` answer carries only the `noul` probability, asthere is no separate `confidence` or `probabilities` field, since the single value already captures P\(true\).



### `confidence`

`confidence` is derived from the full `probabilities` distribution, asit is not simply the largest probability. It is scaled so that a flat distribution, which carries no information, reads `0`, and a distribution that puts all its mass on a single answer reads `1`. For a `score` question it also accounts for the ordering of the levels: probability mass spread across neighbouring levels lowers confidence less than the same mass spread across distant ones, since adjacent levels still agree on roughly where the answer sits. So two answers can share the same top probability yet report different `confidence`.



## Example

A request may ask several questions of different types at once. This one asks a `noul`, a `choice`, and a `score` question about the same `state`:

```
curl --request POST \
  --url "$DEPLOYMENT_URL/systemone" \
  --header "AI-Resource-Group: default" \
  --header "Authorization: Bearer $AUTH_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "model": "sap-rpt-decisions",
    "state": { "review": "Battery dies in an hour and support never replied." },
    "questions": {
        "is_negative": {
            "type": "noul",
            "instructions": "Is this review negative?"
        },
        "topic": {
            "type": "choice",
            "instructions": "Which topic does this review concern?",
            "criteria": {
                "Battery": "Charge, runtime or power issues",
                "Support": "Customer service and responsiveness",
                "Price": "Cost or value for money"
            }
        },
        "satisfaction": {
            "type": "score",
            "instructions": "Rate the customer satisfaction.",
            "criteria": ["Very unhappy", "Unhappy", "Neutral", "Happy", "Very happy"]
        }
    },
    "examples": [
        {
            "state": { "review": "Love it, works perfectly and the team was super helpful." },
            "answers": { "is_negative": false, "topic": "Support", "satisfaction": 4 }
        },
        {
            "state": { "review": "Too expensive for what it does." },
            "answers": { "is_negative": true, "topic": "Price", "satisfaction": 1 }
        },
        {
            "state": { "review": "Battery drains fast but otherwise fine." },
            "answers": { "is_negative": true, "topic": "Battery", "satisfaction": 2 }
        },
        {
            "state": { "review": "Completely useless, broke on day one and nobody helped." },
            "answers": { "is_negative": true, "topic": "Support", "satisfaction": 0 }
        },
        {
            "state": { "review": "Decent value and the battery lasts a full day." },
            "answers": { "is_negative": false, "topic": "Price", "satisfaction": 3 }
        }
    ]
}'

```

Response \(one answer per question, keyed by the question key\):

```
{
  "model": "sap-rpt-decisions",
  "answers": {
    "is_negative": { "type": "noul", "noul": 0.91 },
    "topic": {
      "type": "choice",
      "choice": "Battery",
      "probabilities": { "Battery": 0.74, "Support": 0.21, "Price": 0.05 },
      "confidence": 0.61
    },
    "satisfaction": {
      "type": "score",
      "score": 0.54,
      "legend": { "0": "Very unhappy", "1": "Unhappy", "2": "Neutral", "3": "Happy", "4": "Very happy" },
      "probabilities": { "0": 0.6, "1": 0.3, "2": 0.07, "3": 0.02, "4": 0.01 },
      "confidence": 0.46
    }
  },
  "usage": { "input_tokens": 21, "output_tokens": 3 },
  "metadata": { "num_columns": 4, "num_rows": 6, "num_predictions": 3, "num_query_rows": 1 }
}

```



## Handling Long-Tailed Regression Target Values

A log transform is a useful default for positive, long-tailed targets when a similar percentage error should have a similar impact across small and large values. By compressing the target range, a log transform commonly improves relative accuracy for small and medium values.

For strictly positive targets, use `log(y)` and transform predictions back to the original scale with `exp`.

For non-negative targets that can contain zero values, use `log1p(y)` and transform predictions back with `expm1`.

> ### Note:  
> A log transformation isn't universally better for all use cases. Choose the target scale based on the business cost of prediction errors.

For example, a 1% error on a value of 1,000,000 can be more costly than a 100% error on a value of 1,000. If large absolute errors or rare, high-value outcomes are costly, retain the original target scale.

The distinction is based on the cost of an error rather than the semantic type of the data. For example, currency values can reasonably use either the original scale or a log-transformed scale depending on the business objective.



## Comparing Target Scales

If the appropriate error cost is unclear or the decision is important, evaluate both the original and log-transformed target scales on representative holdout data.

When comparing results, transform predictions generated on the log scale back to the original unit before evaluating business metrics.

Analyze performance separately for low, medium, and high target ranges to understand how each target scale affects prediction quality across the distribution.

> ### Note:  
> Avoid using unqualified MAPE when actual target values can be zero or close to zero, as the metric can become unstable or misleading.

When available, review prediction intervals or quantile estimates in addition to point predictions, especially when rare, high-value outcomes have significant business impact.

