

# Job

A PDF tool that DocSpring ran on your files: split a PDF, render its pages as images, encrypt it, add a watermark, convert HTML or Markdown to PDF, and so on. Create one with the tool's endpoint (POST /jobs/split_pdf, ...). Its files are kept until it expires: `expires_in` seconds after it finishes, or else by the account's expiry setting for the PDF tools.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The job's ID. |  |
|**operation** | **JobOperation** | The tool the job runs, from the endpoint that created it (`split_pdf` for POST /jobs/split_pdf). |  |
|**state** | **JobState** | `pending` until the job has run, then `processed`, or `error` when it couldn't run (`error_message` says why). |  |
|**inputs** | [**List&lt;JobSource&gt;**](JobSource.md) | The files the job reads, in order. Empty for an html_to_pdf or markdown_to_pdf job whose request sent the document itself. |  |
|**options** | **JobOptions** | The tool's options, as they were sent. Passwords are never shown, and options left out aren't either. |  |
|**files** | **List&lt;JobFile&gt;** | The files the job made, in order. Empty until it has run, and once it has expired. |  |
|**credits** | **Integer** | The credits the job used: one unit of the tool's price for up to 10 pages, more for longer or larger files. Null until it has run. |  |
|**metadata** | **Map&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. |  |
|**errorMessage** | **String** | Why the job couldn't run, when `state` is `error`. |  |
|**expired** | **Boolean** | An expired job's files, metadata and input URLs have been deleted. |  |
|**expiresAt** | **OffsetDateTime** | When the job's files are deleted. Null until it finishes. |  |
|**processedAt** | **OffsetDateTime** | When the job ran. Null until then. |  |
|**createdAt** | **OffsetDateTime** | When the job was created. |  |
|**updatedAt** | **OffsetDateTime** | When the job was last updated. |  |



