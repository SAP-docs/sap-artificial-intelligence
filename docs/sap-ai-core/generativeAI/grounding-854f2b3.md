<!-- copy854f2b3c967f43779e3ad795ec5b4132 -->

# Grounding

The grounding module integrates external, domain-specific, or real-time data into generative AI workflows. By enriching pretrained models with contextually relevant information, grounding improves response accuracy and relevance beyond the models’ general training data.

> ### Note:  
> Configuration of the grounding module is consistent across orchestration versions 1 and 2.

Pretrained generative models are trained on broad, general-purpose datasets. They do not have direct access to your organization’s proprietary or real-time data.

Grounding addresses this limitation by:

-   Connecting models to external data sources
-   Retrieving relevant information at runtime
-   Supplying that information as context for generation

This enables more accurate, business-specific, and up-to-date responses.

To index user-provided documents, the grounding module:

1.  Splits the documents into smaller content chunks
2.  Converts the chunks into vector representations \(embeddings\)
3.  Stores the vectors in a vector database

For more information, see [Pipelines API](pipelines-api-d8cc0e3.md) and [Vector API](vector-api-08e3d00.md).

When a user submits a query:

1.  The query is converted into a vector representation.
2.  The vector database is searched for similar content.
3.  Relevant information is returned and supplied to the generative model as context.

For more information, see [Retrieval API](retrieval-api-281e8cf.md).



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_efy_n2s_dgc"/>

## Data Repositories

The following repositories and document types are supported:

-   Microsoft SharePoint

-   AWS S3

-   SFTP

-   SAP Build Work Zone

-   SAP Document Management service

-   Service Now
-   Google Drive


<table>
<tr>
<th valign="top">

Document Repository

</th>
<th valign="top">

Document \(File\) Format

</th>
<th valign="top">

Content Refresh

</th>
<th valign="top">

Document Content

</th>
<th valign="top">

Maximum Number of Documents

</th>
</tr>
<tr>
<td valign="top">

Microsoft SharePoint

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT, JSON

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

AWS S3

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT, JSON

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

SFTP

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

SAP Build Work Zone

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

SAP Document Management service

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

Service Now

</td>
<td valign="top">

Knowledge Base Articles in HTML format

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
<tr>
<td valign="top">

Google Drive

</td>
<td valign="top">

PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT,JSON

</td>
<td valign="top">

Daily

</td>
<td valign="top">

Plain Text

PPT only: Images, Plain Text, Table

</td>
<td valign="top">

Maximum of 8000 Documents per Pipeline

</td>
</tr>
</table>



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_dhc_s2s_dgc"/>

## Grounding Architecture

The grounding architecture in generative AI hub is as follows:

![Architecture diagram showing system components and workflow](images/grounding_e89c744.png)



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_jqm_flh_12c"/>

## Prerequisites

To use the grounding module in the orchestration pipeline, you need to prepare the knowledge base in advance.

Generative AI hub offers multiple options for users to provide data \(prepare a knowledge base\):

-   For Option 1: Upload the documents to a supported data repository and run the data pipeline to vectorize the documents. For more information, see [Pipelines API](pipelines-api-d8cc0e3.md).
-   For Option 2: Provide the chunks of document via Vector API directly. For more information, see [Vector API](vector-api-08e3d00.md).

To use the grounding module, choose from one of the following options.



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_m5z_hlh_12c"/>

## Option 1: Upload the documents to the supported data repository and run Data Pipeline

In this case, the pipeline collects documents and segments the data into chunks. It generates embeddings, which are multidimensional representations of textual information, and stores them efficiently in a vector database.

The process for providing unstructured documents with the Pipeline API looks like this:

![Diagram showing the data pipeline](images/Initial_One-Time_Administrative_Steps_017554a.png)



### Perform Initial One-Time Administrative Steps

Before you can prepare your data for the Pipeline API, you must create a resource group and a generic secret for grounding. For more information, see:

-   [Create a Resource Group for Grounding](create-a-resource-group-for-grounding-e32efa5.md)
-   [Generic Secrets for Grounding](generic-secrets-for-grounding-e1a201c.md)



### Prepare Vector Knowledge Base

You configure the Pipeline API to read unstructured data from data repositories and store it in a vector database. Use the Pipeline API to:

1.  Read unstructured documents from various data repositories. Segment the data into chunks and generate embeddings.
2.  Store the multidimensional representations of the textual information in the vector database.
3.  Provide a repository ID to access the data.

For more information, see [Create a Document Grounding Pipeline Using the Pipelines API](create-a-document-grounding-pipeline-using-the-pipelines-api-d32b146.md).



### Configure Grounding Module in the Orchestration

In the orchestration pipeline, you add configuration for the grounding requests:

1.  Create a grounding request configuration in the orchestration pipeline using the repository IDs and filters.
2.  Run the orchestration pipeline and check that the response refers to the user data.

For more information, see [Using the Grounding Module](using-the-grounding-module-e1c4dd1.md).



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_gzf_jlh_12c"/>

## Option 2: Provide the chunks of document via Vector API directly

In this case, you provide chunks of data directly and store them using the Vector API.

The process for providing chunks of data with the Vector API looks like this:

![Diagram showing the data pipeline](images/Initial_One-Time_Administrative_Steps_017554a.png)



### 

Hover over each action for a description. Click the action for more information.



### Perform Initial One-Time Administrative Steps

Before you can prepare your data for the Vector API, you must create a resource group. For more information, see [Create a Resource Group for Grounding](create-a-resource-group-for-grounding-e32efa5.md).

> ### Note:  
> When working with the Vector API, you don't need to create a generic secret for grounding.



### Prepare Vector Knowledge Base

You provide chunks of information directly and store data in the vector database using the Vector API. Use the Vector API to:

1.  Create collections.
2.  Create documents by directly using the chunks of data provided by users.
3.  Store data in the vector database.
4.  Assign repository IDs to access the data.

For more information, see [Preparing Data Using the Vector API](preparing-data-using-the-vector-api-2a9f149.md).



### Configure Grounding Module in the Orchestration

In the orchestration pipeline, you add configuration for the grounding requests:

1.  Create a grounding request configuration in the orchestration pipeline using the repository IDs and filters.
2.  Run the orchestration pipeline and check that the response refers to the user data.

For more information, see [Using the Grounding Module](using-the-grounding-module-e1c4dd1.md).



<a name="copy854f2b3c967f43779e3ad795ec5b4132__section_wby_jrw_c2c"/>

## Next Steps

Use the Retrieval API to search your data repositories.

For more information, see [Retrieval API](retrieval-api-281e8cf.md).

-   **[Using the Grounding Module](using-the-grounding-module-1a9d3fe.md "")**  


**Related Information**  


[Access the Grounding using the SAP AI SDK for Java](https://sap.github.io/ai-sdk/docs/java/orchestration/chat-completion#grounding)

[Access the Grounding using the SAP AI SDK for JavaScript](https://sap.github.io/ai-sdk/docs/js/orchestration/chat-completion#grounding)

[Access the Grounding using the SAP AI SDK for Python](https://sap.github.io/ai-sdk/docs/python/examples/document-grounding)

