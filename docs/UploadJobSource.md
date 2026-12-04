

# UploadJobSource

A file you uploaded to the URL from GET /uploads/presign.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | **String** | Must be `upload`. |  |
|**cacheId** | **String** | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. |  |
|**filename** | **String** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. |  [optional] |



