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

These are settins needed to be filled out here:
  * **{BACKEND API URL}** - 
  * **{AUTHORITY URL}** -
  * **{CLIENT ID}** - 
  * **{API SCOPE}** - 

