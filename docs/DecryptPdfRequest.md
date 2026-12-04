

# DecryptPdfRequest

The encrypted PDF and its password. A PDF that only limits printing or copying opens without one, and decrypting it removes the limits.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. |  |
|**metadata** | **Map&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. |  [optional] |
|**expiresIn** | **Integer** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. |  [optional] |
|**password** | **String** | The PDF's user or owner password. |  [optional] |



