## The Role Definitions and License Requirements file
### Identifying Required Roles and Licenses
Your **Dynamics environment** contains a large number of roles, but only a select few are assigned to end users and impact the required number of licenses.

To determine which roles are assigned to users, generate a [**User Licensing Count Report**](https://github.com/lulielmo/DynamicsLicenseSummaryTool/wiki/The-Dynamics-User-License-Counts-report) in your Dynamics environment. You can then check the licensing requirements for each role by referring to the following page: [Stay compliant with user licensing requirements: Licensing requirements on the View permissions page](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement#licensing-requirements-on-the-view-permissions-page).

### Selecting Relevant Roles
Only roles that have a **value in the License field** (top left) need to be included in the file. In this example, the relevant roles are **Finance** and **SCM**.
![image](https://github.com/user-attachments/assets/19995e44-6048-4e30-b63e-b833981669cd)

### Preparing the License File
For each role that requires a license:

1. Create a row in the file.
2. Enter "**1**" in the corresponding column(s) for the required license(s).

For example, the role **EXP_Invoicing** has the following values in the License field:

![image](https://github.com/user-attachments/assets/74f084e7-d9ee-41a0-9be4-2ffedc65684e)

As a result, a row is created with "**1**" in the **Finance**, **SCM**, and **Project** columns.

![image](https://github.com/user-attachments/assets/0b46c74b-7c4c-4576-a1f7-a27405009228)

