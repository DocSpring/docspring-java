

# HtmlEngineOptions

How an HTML template's PDFs are printed.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**format** | **PageFormat** | The paper size. `Custom` uses `width` and `height`. |  |
|**width** | **String** | The page width for the `Custom` format, with a unit (`8.5in`, `210mm`), from 0.05in to 200in. |  [optional] |
|**height** | **String** | The page height for the `Custom` format, with a unit, from 0.05in to 200in. |  [optional] |
|**scale** | **BigDecimal** | How much to scale the page, from 0.1 to 2, such as `0.8`. `1` prints it at its normal size. |  |
|**landscape** | **Boolean** | Print pages in landscape orientation. |  |
|**printBackground** | **Boolean** | Print the background the template's CSS gives the whole page (on `html` or `body`), inside the page margins. Other elements' backgrounds always print. |  |
|**marginTop** | **String** | The top margin, with a unit, such as `1in` or `20mm`. The top and bottom margins together must be less than the page's height. |  |
|**marginBottom** | **String** | The bottom margin, with a unit. |  |
|**marginLeft** | **String** | The left margin, with a unit. The left and right margins together must be less than the page's width. |  |
|**marginRight** | **String** | The right margin, with a unit. |  |



