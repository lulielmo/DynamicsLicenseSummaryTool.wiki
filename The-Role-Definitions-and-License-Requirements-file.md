Your Dynamics environment contains a large number of roles however thare is probably only a select few of them that are assigned to end users and that affect the needed number of licenses.

More specifically, if you create a user licensing count report in your dynamics environment you can see what roles that are assigned to users. For each role you can view the licensing requirement as described on the following page. https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/sysadmin/stay-compliant-user-license-requirement#licensing-requirements-on-the-view-permissions-page

Only assigned roles that contain a value in the license field (top left) needs to be added to the file. In this case Finance and SCM.
![image](https://github.com/user-attachments/assets/19995e44-6048-4e30-b63e-b833981669cd)

For each role that needs a license, create a row in the file and enter the digit 1 in the corresponding column for the needed license(es).
