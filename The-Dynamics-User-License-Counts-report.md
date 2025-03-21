## The Dynamics User License Counts Report
Information about the **User License Counts report** can be found on the official Microsoft page: 
[Stay compliant with user licensing requirements: User license counts report](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement#user-license-counts-report).

### How to Generate the Report
The easiest way to locate the form for generating the report is to use the search bar and type **"license"**. The system will suggest multiple options—select **User License Counts**.
> [!NOTE]
> The report's name may be localized based on your system's regional and language settings, so adjust accordingly.

Ensure that the **date** is set to the desired time period (e.g. today). The slider setting does not seem to have any effect on the data needed for the summary.

### Example Output

The generated report will look something like this:

![image](https://github.com/user-attachments/assets/4cc2e7a2-4855-42c1-be6a-9c6fadedcb7b)

_(image credit: Microsoft)_

Export the output as an **Excel file** and save it somewhere where you can pass in on to the Python script.

