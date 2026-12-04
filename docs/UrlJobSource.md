

# UrlJobSource

A file to download from a URL (up to 100 MB).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | **String** | Must be `url`. |  |
|**url** | **String** | For a `url` input, the URL to download the file from. Removed once the job expires. |  |
|**filename** | **String** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. |  [optional] |



