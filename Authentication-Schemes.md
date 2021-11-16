NorthWind CMS and PFS supports both LDAP authentication and Okta OIDC authentication and authorization. Anyone can be enabled by changing value in AppSettings.json file.
```
  "EnableOkta": false,
```
If you configure EnableOkta=true, it will use Okta as Identity Server otherwise LDAP as identity Server.
Here are the quick description and configuration details about them.

### LDAP Authentication
CMS or PFS can use NorthWind On-Promises LDAP to authenticate users. Below is the configuration used to access LDAP. The Authentication for both CMS and PFS are centralized will be done on CMS site. 
```
 "LDAPConnection": {
    "LDAPServer": "LDAP://if-dc3.nwindenv.com/",
    "LDAPDomainController": "DC=nwindenv,DC=com",
    "LDAPUsername": "",
    "LDAPPassword": ""
  },
```

All the login, authentication, and cookie management are done in LoginController. It is in Northwind.Web.Infrastructure project which is referenced by CMS to utilize features of Northwind.Web.Infrastructure.
a.Login
The login page will be rendered and authenticated LoginController. 
1. Login-Get Method
   Login Get controller will render the login page if and only if LDAP authentication is enabled. There are 2 major functions on this.
   > a)Render Login – This will render the login page

   > b)Redirect if already authenticated – If already logged in redirect to the destination page.
2. Login – POST Method
Login Post method will authentication user against LDAP. After successful authentication, it will call SetClaimsAndLogin method to set values in claims and complete the login process, and redirect to destination page.
Following values will be set in Cookies for logged-in users.
```
            identity.AddClaim(new Claim(ClaimTypes.Name, user.UserGuid.ToString()));
            identity.AddClaim(new Claim(ClaimTypes.Email, GetNotNullFieldValue(user.WorkEmail)));
            identity.AddClaim(new Claim(ClaimTypes.GivenName, GetNotNullFieldValue(user.Firstname)));
            identity.AddClaim(new Claim(ClaimTypes.Surname, GetNotNullFieldValue(user.Lastname)));
            identity.AddClaim(new Claim(ClaimTypes.Upn, GetNotNullFieldValue(user.Username)));
            identity.AddClaim(new Claim("token", tokenString));
            identity.AddClaim(new Claim("fullName", GetNotNullFieldValue(user.Firstname) + " " + GetNotNullFieldValue(user.Lastname)));
```

### Okta OIDC Authentication
CMS and PFS can be authenticated using Okta as Identity Provider instead of LDAP. It uses OIDC authentication flow for authorization. Below is the configuration for Okta OpenID Connection.
```
  "Okta": {
    "IssuerUrl": "https://dev-833901.okta.com/oauth2/default",
    "BaseUrl": "https://dev-833901.okta.com",
    "ClientId": "",
    "ClientSecret": "",
    "SignoutUrl": "http://localhost:59999/LogoutComplete"
  },
```
#### To integrate Okta with CMS and PFS, we are using following package.
> Microsoft.AspNetCore.Authentication.OpenIdConnect

Since Okta integrated as IDP, the log screen is Okta hosted login. All the login processes are done within Okta hosted pages. Once authentication process is completed and authorization process starts, Okta redirected back to callback path configured path which is /Authorize/Callback. It is a virtual page created and consumed by OpenIDConnect package. Below is the configuration which completes the Authorization and set values in claims. After successful login it will redirect back to destination page. Default claims whatever Okta as IDP sends to CMS will be set in claims automatically in user’s claims. There are few more custom claims required, which will be set after successfully authorized. All the configurations are in startup.cs in Northwind.Web.Infrastructure.
```
 .AddOpenIdConnect("Northwind.App", options => {
                    options.Authority = Configuration.GetSection("Okta:IssuerUrl").Value;
                    options.ClientId = Configuration.GetSection("Okta:ClientId").Value;
                    options.ClientSecret = Configuration.GetSection("Okta:ClientSecret").Value;
                    options.CallbackPath = "/Authorize/Callback";
                    options.SaveTokens = true;
                    options.ResponseType = "code";
                    options.SignInScheme = CookieAuthenticationDefaults.AuthenticationScheme;
                    options.Scope.Add("email");
                    options.SignedOutCallbackPath = "/oidc-logout";
                    options.Events = new OpenIdConnectEvents
                    {
                        OnTokenValidated = async ctx =>
                        {
                            var service = ctx.HttpContext.RequestServices.GetService(typeof(IUserService)) as IUserService;
                            var appIdentity = ctx.Principal.Identity as ClaimsIdentity;
                            var username = appIdentity.Claims.Where(c => c.Type == "preferred_username").SingleOrDefault().Value;
                            var isSimulated = false;
                            var orgUsername = "";
                            var user = service.GetUserByUsername(username);
                            var isSuperAdmin = service.IsSystemAdmin(user.UserGuid);
                            if (ctx.Request.Cookies.Keys.Contains("Migrating-User") && isSuperAdmin)
                            {
                                isSimulated = true;
                                orgUsername = username;
                                username = ctx.Request.Cookies["Migrating-User"];
                                ctx.Response.Cookies.Delete("Migrating-User");
                                user = service.GetUserByUsername(username);
                            }

                            if (user != null)
                            {
                                if (isSimulated)
                                {

                                    var dictionary = new Dictionary<string, string>();
                                    var orgUser = service.GetUserByUsername(orgUsername);

                                    dictionary.Add(ClaimTypes.Name, orgUser.UserGuid.ToString());
                                    //dictionary.Add(ClaimTypes.Email, GetNotNullFieldValue(orgUser.WorkEmail));
                                    dictionary.Add(ClaimTypes.GivenName, GetNotNullFieldValue(orgUser.Firstname));
                                    dictionary.Add(ClaimTypes.Surname, GetNotNullFieldValue(orgUser.Lastname));
                                    dictionary.Add(ClaimTypes.Upn, GetNotNullFieldValue(orgUsername));
                                    dictionary.Add("fullName", GetNotNullFieldValue(orgUser.DisplayName));

                                    appIdentity.AddClaim(new Claim("OriginalUserClaims", Newtonsoft.Json.JsonConvert.SerializeObject(dictionary)));
                                }

```