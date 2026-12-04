

# HTMLToPdfRequest

A page of HTML to convert to PDF, as `html` or as a file in `input` (one of them), with the page's settings. The Standard engine converts it unless you ask for Chromium: it doesn't run JavaScript, so a page with a script element fails with a message that says to send `engine` `chromium`. Images, stylesheets and fonts the page links to are downloaded, and on the Standard engine a link that can't be downloaded fails the job with a message naming it.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. |  [optional] |
|**expiresIn** | **Integer** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. |  [optional] |
|**html** | **String** | The page's HTML, with its CSS in `&lt;style&gt;` elements or linked stylesheets. Up to 10 MB. The request body as a whole is limited to 10 MB too, so send a large page as a file in `input` (also up to 10 MB). |  [optional] |
|**engine** | **JobHtmlEngine** | What converts the page. `standard` (the default) is DocSpring's own engine: fast, and it doesn't run JavaScript. `chromium` prints the page with Chromium, which runs its JavaScript. |  [optional] |
|**scale** | **BigDecimal** | The scale Chromium prints the page at. Default 1. Only with `engine` `chromium`. |  [optional] |
|**headerHtml** | **String** | HTML printed in each page's top margin. An element with the class `pageNumber`, `totalPages` or `date` gets the page's number, the number of pages or today's date. Give its text a `font-size`. |  [optional] |
|**footerHtml** | **String** | HTML printed in each page's bottom margin, with the same classes as `header_html`. |  [optional] |
|**pageSize** | **JobPageSize** | The paper size. Default `Letter`. Don't send it with `width` and `height`. |  [optional] |
|**width** | **String** | A custom page's width, such as `8.5in` or `210mm`. Send it with `height`. |  [optional] |
|**height** | **String** | A custom page's height, such as `11in` or `297mm`. Send it with `width`. |  [optional] |
|**landscape** | **Boolean** | Turn the page on its side. Default false. |  [optional] |
|**margin** | [**JobPageMargin**](JobPageMargin.md) | The page's margins. Each side's default is `1in`. |  [optional] |
|**printBackground** | **Boolean** | Print the page's own background (what `html` or `body` sets). Default false. |  [optional] |



