### Introduction

This guide provides straightforward instructions for creating a custom Sign-In UI for your company using the Admin UI and Rest API. This approach eliminates the need for developing and deploying a separate sign-in application.

### Prerequisites

- Ensure your VIP Authentication Hub is upgraded to version 2.2 or higher.

### Current Capabilities

- Customize the logo and background.
- Integrate custom CSS through the Branding API or Admin UI.
- Modify text using the Locale API.

### Limitations

- Adding additional hyperlinks or logic is not supported.
- It is not possible to change the absolute positioning of certain elements.

### Steps to Customize Your Sign-In UI

1. **Customize Logo and Background via Admin UI**
   
2. **Add Custom CSS**
   - **Via REST API:** Update custom styles through API calls.
   - **Via Admin UI (Recommended):**
     - Utilize Chrome's Inspect Element feature for testing changes.
     - Apply all attribute styles of the element type you wish to modify.
   
3. **Create a New Locale for Custom Wording**
   - **Obtain System Admin Access Token:** First, generate a new locale using the System Admin API. A sample payload will be provided for guidance.
   - **Add the Locale to Your Tenant:** Utilize the Tenant Admin API to add the new locale to your tenant.
   - **Update Branding Settings:** Apply the new locale by updating your branding settings to include the newly added locale and the localeStrategy.

### References

- For localizing the Sign-In UI, refer to [Localizing the SignIn UI](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/vip-authentication-hub/2-2/Using/Management-APIs/localizing-the-signin-user-interface.html).
- To update Tenant Custom CSS, visit [Update TenantCustomCSS](https://techdocs.broadcom.com/us/en/symantec-security-software/identity-security/vip-authentication-hub/2-2/Using/Sign-In-UI-branding.html#concept.dita_1e678e3d-7d1d-495e-b516-84be1dd6eba5_brandingsteps).
