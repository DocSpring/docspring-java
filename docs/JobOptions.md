

# JobOptions

A job's options. Each tool has its own; a job has only its tool's.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**pages** | **String** | The pages the tool used, such as `1-3,5,8-z`. |  [optional] |
|**pagesPerFile** | **Integer** | split_pdf's pages per file. |  [optional] |
|**ranges** | **List&lt;String&gt;** | split_pdf's ranges, one per file. |  [optional] |
|**angle** | **BigDecimal** | rotate_pages' turn in degrees clockwise, or watermark_pdf's angle in degrees anticlockwise. |  [optional] |
|**permissions** | **PdfPermissions** | encrypt_pdf's permissions. |  [optional] |
|**text** | **String** | watermark_pdf's text, or add_page_numbers' label. |  [optional] |
|**fontSize** | **BigDecimal** | The text's size in points. |  [optional] |
|**color** | **String** | watermark_pdf's text color. |  [optional] |
|**opacity** | **BigDecimal** | watermark_pdf's opacity. |  [optional] |
|**layer** | **String** | Whether watermark_pdf put its text `over` or `under` the page content. |  [optional] |
|**position** | **String** | Where add_page_numbers put the numbers, such as `bottom_center`. |  [optional] |
|**startAt** | **Integer** | add_page_numbers' first number. |  [optional] |
|**format** | **String** | pdf_to_images' image format, `png` or `jpg`. |  [optional] |
|**dpi** | **Integer** | pdf_to_images' resolution in dots per inch. |  [optional] |
|**quality** | **Integer** | pdf_to_images' JPEG quality. |  [optional] |
|**pageSize** | **String** | images_to_pdf's page size, or html_to_pdf's and markdown_to_pdf's paper size. |  [optional] |
|**width** | **String** | html_to_pdf's and markdown_to_pdf's custom page width. |  [optional] |
|**height** | **String** | html_to_pdf's and markdown_to_pdf's custom page height. |  [optional] |
|**landscape** | **Boolean** | Whether html_to_pdf or markdown_to_pdf turned the page on its side. |  [optional] |
|**margin** | **Map&lt;String, Object&gt;** | html_to_pdf's and markdown_to_pdf's page margins (`top`, `right`, `bottom`, `left`). |  [optional] |
|**printBackground** | **Boolean** | Whether html_to_pdf or markdown_to_pdf printed the page's own background. |  [optional] |
|**engine** | **String** | The engine an html_to_pdf job asked for, `standard` or `chromium`. |  [optional] |
|**scale** | **BigDecimal** | html_to_pdf's scale on Chromium. |  [optional] |



