SafeExchange web interface is a static website. It is SPA, which is used to access backend API as impersonated user.

Prerequisite is that there is an Azure AD App, [HERE](https://github.com/yury-opolev/safeexchange/wiki/Initial-Setup-of-Azure-AD-Application-for-SafeExchange) are steps to register it.

SafeExchange Web interface is built with **Blazor**, and has one settings file: [appsettings.json](https://github.com/yury-opolev/safeexchange.blazorpwa/blob/main/SafeExchange.BlazorPWA/wwwroot/appsettings.json).

Here is it's content:

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "BackendApi": {
    "BaseAddress": "{BACKEND API URL}"
  },
  "AzureAdB2C": {
    "Authority": "{AUTHORITY URL}",
    "ClientId": "{CLIENT ID}",
    "ValidateAuthority": false
  },
  "AccessTokenScopes": [ "{API SCOPE}" ],
  "AdditionalScopesToConsent": [ "{ADDITIONAL SCOPE}" ]
}
```

These are settings needed to be filled out here:
  * **{BACKEND API URL}** - this is backend **Function App URI**, see [THIS](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend) page how to set it up.
  * **{AUTHORITY URL}** - this is URL in format of **`https://login.microsoftonline.com/{TENANT}`**, where **{TENANT}** is your **Tenant ID** in Azure.
  * **{CLIENT ID}** - this is **Azure AD Application ID**, see how to register it [HERE](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend).
  * **{API SCOPE}** - this is your **Azure AD Application** exposed scope, see [HERE](https://github.com/yury-opolev/safeexchange/wiki/How-to-setup-Azure-Resources-for-SafeExchange-backend).
  * **{ADDITINOAL SCOPE}** - this can be **User.Read** Graph scope, see [HERE](https://learn.microsoft.com/en-us/graph/permissions-reference#userread), used only when safeexchange instance is configured to use 'Microsoft Entra ID' groups.

In order for this web interface to be able to access API, backend service (in our case it is **Azure Function App**) needs to be created and running, please see this [README](https://github.com/yury-opolev/safeexchange#readme).
