# AppSetting Property


```
App setting with property detail
``````
| Property      |  Value |	Remarks |
|---------|-------------|--------------|
| SiteUrl|  http://localhost:59999 | Hosted base url of the CMS |
| CDNUrl |    http://localhost:59592 | Base url for cdn  |
| PFSSiteUrl | http://localhost:59440 | Base url for PFS   |
| CORSUrls | ["http://localhost:59999", "http://localhost:59440", "http://localhost:59592"] | Base URL array for CORS|
| DocumentRoot | C:\\DocumentRoot | Root path for contract file storage|
|PublicHomeArticleRootPath|C:\\HomeArticleFiles | This is root folder path for the article images |
|PublicDocumentPath | /Files | Under this folder, files are placed that are publicly available |
| EnableOkta | false | To enable/disable okta login|
|fileBasePath| wwwroot/Templates | Path for templates like workbreaddown structure |
|wbsTemplateFile | WorkBreakDownStructureTemplate.csv | Template file of work break down structure |
| employeeBillingRatesTemplate | EmployeeBillingRatesTemplate.csv | Template file of employee billing rates|
| subContractorBillingRatesTemplate | SubcontractorLaborBillingRatesTemplate.csv | Template file of subcontract labor|
| IsCheckedDuplicateContractNumber | false | To enable/disable checking duplicate contract number|
| FileUploadWaitMessage | File Upload is in progress. This may take several minutes depending on file size. Please wait..  | Message on file upload |
| DisallowedExtensions | .html, .exe, .bat, .asp, .aspx, .sql | To restrict extension of upload file |
| BasePathForPnet | http://localhost/pnet | Base URL for Pnet|
| hash | *dRQIeG?f-y=0P)-Q/Ba;wsHUw&9dGQQR.F:%qqx97m*M0/`'9DQ%O1;$W[0k<* | this is used to hash winauth
| WindowsAuthUrl | http://localhost:51367 | Url fow windows authentication |
| WindowsAuthWait | 2000 | Timeout for windows authentication |
| ContractNodeURL | https://dashboard.northwindgrp.com/project/info/ | Base URL for contract node |
| resourceVersion| 0.0.1 | To maintain version of the js file |
| thumbnail | "width": "50", "height": "50" | Size of thumbnail| For the image size of thumbnail |
````

App setting with section

``````
| Section | Property | Value | Remarks |
|---------|-------------|--------------| -----------|
| Logging | Default | Debug | Default value for log |
|| System | Information | For logging |
|| Microsoft | Information | For logging |
| Okta ||||
|| IssuerUrl | https://dev-833901.okta.com/oauth2/default | Url of the okta |
|| BaseUrl | https://dev-833901.okta.com | Base URL of okta |
|| ClientId | 0oaawhslkJg8FZuiN4x6| Token key provided by okta |
|| ClientSecret | tB2mc3VcaEwGaBoMurpf0vIimA1M9QOR2x6sF6dM | Secrect key provided by okta |
|| SignoutUrl | http://localhost:59999/LogoutComplete | signout url |
| RevenueRecognitionTrigger ||||
|| FirmFixedAwardAmount | 250000 | Threshold amount for Firm fixed type |
|| CostPlusAwardAmount | 500000 | Threshold amount for cost plus type |
|| TimeAndMaterials | 150000000 | Threshold amount for time and material type|
| LBYDProjectValue | fundedAmount | 250000 | Threshold funded amount for lbyd project |
| WBSFundedAmountForPC | fundedAmount | 250000 | Threshold funded amount for PC in wbs |
| ContractType | ContractTypeWithOptions | 8(a) | To display option for set aside |
| ContractRepresentatives ||||
|| ProjectManager | PROJECT-MANAGER | Key for project manager |
|| ContracRepresentative | CONTRACT-REPRESENTATIVE | Key for contract representative |
|| AccountRepresentative | ACCOUNT-REPRESENTATIVE | Key for account representative |
| AdministrativeContract ||||
|| Office | DOE-EMCBC | Office for DCCA contract brief page |
|| Address | 550 Main Street, Room  7-010, Cincinnati, OH 452020 | Address for DCCA contract brief page | 
|| Phone | 513-236-8438 | Phone number for DCCA contract brief page |
|| PointOfContact | Adam Recto | Contact representative for DCCA contract brief page|
| Application | secret | *dRQIeG?f-y=0P)-Q/Ba;wsHUw&9dGQQR.F:%qqx97m*M0/`'9DQ%O1;$W[0k<* ||
| ConnectionStrings ||| Connection string setup for CMS and PFS|
|| ESSConnectionString |  | connectionstring for CMS|
|| PFSConnectionString |  | Connectionstring for PFS|
| LDAPConnection ||| LDAP setup configuration|
|| LDAPServer | LDAP://if-dc3.nwindenv.com/ | LDAP server|
|| LDAPDomainController | DC=nwindenv,DC=com | LDAP domain controller|
|| LDAPUsername |  | Valid username for connection|
|| LDAPPassword |  | Valid password for connection|
| EmailService ||| Setup for email |
|| fromMailAddress | emailadd@gmail.com | Email address of sender |
|| smtpServer | smtp.office365.com | SMTP Server name |
|| smtpPortNumber | 587 | Port number of the server |
|| username | username123 | Username to be used for server connection|
|| password | password123 | Password of the specified username|
|| enableSSL | true | To enable SSL |
|| mode | Auto/Off/Dev | Mode for email notification |
|| devEmailAddress | email addresses | Email address of dev for testing|
| Costpoint ||||
|| BaseUrl | https://nwg-cp-integrator-development.azurewebsites.net/api | Base URL of the endpoint|
|| Token | G9ash34nsasdfhnf42315sf9n345z98ddfvnkfa8hr | Token key to be passed while calling endpoint|
|| WbsParentDigit | 6 | Length of the parent wbs code |
|| LeftPad | 0 | Left padding digit |
````
