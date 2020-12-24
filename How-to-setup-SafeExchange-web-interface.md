SafeExchange web interface is a static website. It is SPA, which is used to access backend API as impersonated user.

Prerequisite is that there is an Azure AD App, [HERE](https://github.com/yury-opolev/safeexchange/wiki/Initial-Setup-of-Azure-AD-Application-for-SafeExchange) are steps to register it.

SafeExchange Web interface is built with **Blazor**, and has one settings file: [appsettings.json](https://github.com/yury-opolev/safeexchange.blazorpwa/blob/main/SafeExchange.BlazorPWA/wwwroot/appsettings.json).

Here is it's content:

```
{
  "BackendApi": {
    "BaseAddress": "{BACKEND API URL}"
  },
  "AzureAdB2C": {
    "Authority": "{AUTHORITY URL}",
    "ClientId": "{CLIENT ID}",
    "ValidateAuthority": false
  },
  "AccessTokenScopes": [ "{API SCOPE}" ]
}
```

These are settings needed to be filled out here:
  * **{BACKEND API URL}** - this is backend **Function App URI**, see [THIS](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend) page how to set it up.
  * **{AUTHORITY URL}** - this is URL in format of **`https://login.microsoftonline.com/{TENANT}`**, where **{TENANT}** is your **Tenant ID** in Azure.
  * **{CLIENT ID}** - this is **Azure AD Application ID**, see how to register it [HERE](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend).
  * **{API SCOPE}** - this is your **Azure AD Application** exposed scope, see [HERE](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend).

In order for this web interface to be able to access API, backend service (in our case it is **Azure Function App**) needs to be configured to allow **CORS** requests from web interface.
There are many ways to host static sites on Azure. One of them is to use **Azure Storage Account**. Azure Storage V2 has 'Static website' option, so it is possible to build and deploy **SafeExchange.BlazorPWA** solution to local folder, and then to upload to static website **BLOB** container. It is also possible to setup CDN for the static website, and setup custom domain name. As soon as you know **URI** of your static website, please go to your backend **Azure Function App** and add that URI to **'Allowed Origins'** list under **'CORS'** settings.
