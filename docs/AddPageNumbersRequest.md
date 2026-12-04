

# AddPageNumbersRequest

The PDF, and where to put the page numbers.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. |  |
|**metadata** | **Map&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. |  [optional] |
|**expiresIn** | **Integer** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. |  [optional] |
|**text** | **String** | The label, where `{page}` is the page's number and `{total}` the last number. Default `Page {page} of {total}`. Latin letters, numbers and punctuation (the Windows-1252 characters). |  [optional] |
|**position** | **PageNumberPosition** | Where the number goes. Default `bottom_center`. |  [optional] |
|**fontSize** | **BigDecimal** | The text's size in points. Default 10. |  [optional] |
|**startAt** | **Integer** | The first numbered page's number. Default 1. |  [optional] |
|**pages** | **String** | The pages to number, such as `2-z` to skip a cover page. Default every page. |  [optional] |



