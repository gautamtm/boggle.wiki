# AppSetting Property

App setting property detail
```

``````
| Property      |  Value |	Remarks |
|---------:|-------------:|--------------:|
| SiteUrl|  http://localhost:59999 | Base hosted url of the CMS |
| CDNUrl |    http://localhost:59592 | Base url for cdn  |
| PFSSiteUrl | http://localhost:59440 | Base url for PFS   |
| CORSUrls | ["http://localhost:59999","http://localhost:59440","http://localhost:59592"] | Base URL array for CORS|
| DocumentRoot | C:\\DocumentRoot | Root path for contract file storage|
|PublicHomeArticleRootPath|C:\\HomeArticleFiles | This is root folder path for the article images |
|PublicDocumentPath | /Files | Under this folder, files are placed that are publicly available |
| EnableOkta | false | To enable/disble okta login|
|fileBasePath| wwwroot/Templates | Path for templates like workbreaddown structure |
|wbsTemplateFile | WorkBreakDownStructureTemplate.csv | Template file of work break down structure |
| employeeBillingRatesTemplate | EmployeeBillingRatesTemplate.csv | Template file of employee billing rates|
| subContractorBillingRatesTemplate | SubcontractorLaborBillingRatesTemplate.csv | Template file of subcontract labor|
| IsCheckedDuplicateContractNumber | false | To enable/disable checking duplicate contract number|
| FileUploadWaitMessage | File Upload is in progress. This may take several minutes depending on file size. Please wait..  | Message on file upload |
| DisallowedExtensions | .html, .exe, .bat, .asp, .aspx, .sql | To restrict extension of upload file |
| BasePathForPnet | http://localhost/pnet |
| hash | *dRQIeG?f-y=0P)-Q/Ba;wsHUw&9dGQQR.F:%qqx97m*M0/`'9DQ%O1;$W[0k<* | this is used to hash winauth
| WindowsAuthUrl | http://localhost:51367 |
| WindowsAuthWait | 2000 | Timeout for windows authentication |
| ContractNodeURL | https://dashboard.northwindgrp.com/project/info/ |
| resourceVersion| 0.0.1 | To maintain version of the js file |
| thumbnail | "width": "50", "height": "50" | Size of thumbnail| For the image size of thumbnail |
````

 App setting with section

``````
| Section | Property | Value | Remarks |
|---------:|-------------:|--------------:| -----------:|
| Logging | Default | Debug |  |
|| System | Information ||
|| Microsoft | Information ||
| Okta ||||
|| IssuerUrl | https://dev-833901.okta.com/oauth2/default ||
|| BaseUrl | https://dev-833901.okta.com ||
|| ClientId | 0oaawhslkJg8FZuiN4x6|  |
|| ClientSecret | tB2mc3VcaEwGaBoMurpf0vIimA1M9QOR2x6sF6dM ||
|| SignoutUrl | http://localhost:59999/LogoutComplete ||
| RevenueRecognitionTrigger ||||
|| FirmFixedAwardAmount | 250000 ||
|| CostPlusAwardAmount | 500000 ||
|| TimeAndMaterials | 150000000 ||
| LBYDProjectValue | fundedAmount | 250000 ||
| WBSFundedAmountForPC | fundedAmount | 250000 ||
| ContractType | ContractTypeWithOptions | 8(a) ||
| ContractRepresentatives ||||
|| ProjectManager | PROJECT-MANAGER ||
|| ContracRepresentative | CONTRACT-REPRESENTATIVE ||
|| AccountRepresentative | ACCOUNT-REPRESENTATIVE ||
| AdministrativeContract ||||
|| Office | DOE-EMCBC ||
|| Address | 550 Main Street, Room  7-010, Cincinnati, OH 452020 ||
|| Phone | 513-236-8438 ||
|| PointOfContact | Adam Recto ||
| Application | secret | *dRQIeG?f-y=0P)-Q/Ba;wsHUw&9dGQQR.F:%qqx97m*M0/`'9DQ%O1;$W[0k<* ||
| ConnectionStrings ||||
|| ESSConnectionString |  ||
|| PFSConnectionString |  ||
| LDAPConnection ||||
|| LDAPServer | LDAP://if-dc3.nwindenv.com/ ||
|| LDAPDomainController | DC=nwindenv,DC=com ||
|| LDAPUsername |  ||
|| LDAPPassword |  ||
| EmailService ||||
|| fromMailAddress | emailadd@gmail.com ||
|| smtpServer | smtp.office365.com ||
|| smtpPortNumber | 587 ||
|| username |  ||
|| password | password ||
|| enableSSL | true ||
|| mode | Auto/Off/Dev ||
|| devEmailAddress | email addresses ||
| Costpoint ||||
|| BaseUrl | https://nwg-cp-integrator-development.azurewebsites.net/api ||
|| Token | G9ash34nsasdfhnf42315sf9n345z98ddfvnkfa8hr ||
|| WbsParentDigit | 6 ||
|| LeftPad | 0 ||
````
