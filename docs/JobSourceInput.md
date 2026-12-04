

# JobSourceInput

A file a job reads.

## oneOf schemas
* [Base64JobSource](Base64JobSource.md)
* [CombinedPdfJobSource](CombinedPdfJobSource.md)
* [CustomFileJobSource](CustomFileJobSource.md)
* [JobFileJobSource](JobFileJobSource.md)
* [SubmissionJobSource](SubmissionJobSource.md)
* [UploadJobSource](UploadJobSource.md)
* [UrlJobSource](UrlJobSource.md)

## Example
```java
// Import classes:
import com.docspring.JobSourceInput;
import com.docspring.Base64JobSource;
import com.docspring.CombinedPdfJobSource;
import com.docspring.CustomFileJobSource;
import com.docspring.JobFileJobSource;
import com.docspring.SubmissionJobSource;
import com.docspring.UploadJobSource;
import com.docspring.UrlJobSource;

public class Example {
    public static void main(String[] args) {
        JobSourceInput exampleJobSourceInput = new JobSourceInput();

        // create a new Base64JobSource
        Base64JobSource exampleBase64JobSource = new Base64JobSource();
        // set JobSourceInput to Base64JobSource
        exampleJobSourceInput.setActualInstance(exampleBase64JobSource);
        // to get back the Base64JobSource set earlier
        Base64JobSource testBase64JobSource = (Base64JobSource) exampleJobSourceInput.getActualInstance();

        // create a new CombinedPdfJobSource
        CombinedPdfJobSource exampleCombinedPdfJobSource = new CombinedPdfJobSource();
        // set JobSourceInput to CombinedPdfJobSource
        exampleJobSourceInput.setActualInstance(exampleCombinedPdfJobSource);
        // to get back the CombinedPdfJobSource set earlier
        CombinedPdfJobSource testCombinedPdfJobSource = (CombinedPdfJobSource) exampleJobSourceInput.getActualInstance();

        // create a new CustomFileJobSource
        CustomFileJobSource exampleCustomFileJobSource = new CustomFileJobSource();
        // set JobSourceInput to CustomFileJobSource
        exampleJobSourceInput.setActualInstance(exampleCustomFileJobSource);
        // to get back the CustomFileJobSource set earlier
        CustomFileJobSource testCustomFileJobSource = (CustomFileJobSource) exampleJobSourceInput.getActualInstance();

        // create a new JobFileJobSource
        JobFileJobSource exampleJobFileJobSource = new JobFileJobSource();
        // set JobSourceInput to JobFileJobSource
        exampleJobSourceInput.setActualInstance(exampleJobFileJobSource);
        // to get back the JobFileJobSource set earlier
        JobFileJobSource testJobFileJobSource = (JobFileJobSource) exampleJobSourceInput.getActualInstance();

        // create a new SubmissionJobSource
        SubmissionJobSource exampleSubmissionJobSource = new SubmissionJobSource();
        // set JobSourceInput to SubmissionJobSource
        exampleJobSourceInput.setActualInstance(exampleSubmissionJobSource);
        // to get back the SubmissionJobSource set earlier
        SubmissionJobSource testSubmissionJobSource = (SubmissionJobSource) exampleJobSourceInput.getActualInstance();

        // create a new UploadJobSource
        UploadJobSource exampleUploadJobSource = new UploadJobSource();
        // set JobSourceInput to UploadJobSource
        exampleJobSourceInput.setActualInstance(exampleUploadJobSource);
        // to get back the UploadJobSource set earlier
        UploadJobSource testUploadJobSource = (UploadJobSource) exampleJobSourceInput.getActualInstance();

        // create a new UrlJobSource
        UrlJobSource exampleUrlJobSource = new UrlJobSource();
        // set JobSourceInput to UrlJobSource
        exampleJobSourceInput.setActualInstance(exampleUrlJobSource);
        // to get back the UrlJobSource set earlier
        UrlJobSource testUrlJobSource = (UrlJobSource) exampleJobSourceInput.getActualInstance();
    }
}
```


