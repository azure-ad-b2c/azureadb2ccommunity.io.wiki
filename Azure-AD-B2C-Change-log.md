
## November, 2019
- [New] [Use the Azure portal to create and delete consumer users in Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/manage-users-portal)

- [New] [app registration experience](https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-register-applications?tabs=applications). With the new UX (in preview), you manage your Azure AD and Azure AD B2C applications in the same place.

- [Update] [Azure Active Directory B2C Monthly Active Users (MAU) pricing model](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-how-to-enable-billing)

- [Fix] When using `AlwaysUseDefaultValue` (in input claims or output claims) with a [claim resolver](https://docs.microsoft.com/en-us/azure/active-directory-b2c/claim-resolver-overview) . If the claim resolve is missing, B2C returns an empty string (without error message). For example, if the query string parameter `idp` is missing, the `selected_idp` contains an empty string.

    ```XML
    <InputClaim ClaimTypeReferenceId="selected_idp" DefaultValue="{OAUTH-KV:idp}" AlwaysUseDefaultValue="true" />
    ```


<InputClaim ClaimTypeReferenceId="selected_idp" DefaultValue="{OAUTH-KV:custom_param}" AlwaysUseDefaultValue="true" />

## October, 2019 
- [New] [Manage password protection settings](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-reference-threat-management#manage-password-protection-settings)

- [New] [Use MS Graph API to perform CRUD operations against User Flows](https://docs.microsoft.com/en-us/graph/api/resources/identityuserflow?view=graph-rest-beta)

- [New] [Use MS Graph API to perform CRUD operations against Custom Policies](https://docs.microsoft.com/en-us/graph/api/resources/trustframeworkpolicy?view=graph-rest-beta)

- [New] [Use MS Graph API to perform CRUD operations against IEF Key Containers](https://docs.microsoft.com/en-us/graph/api/resources/trustframeworkkeyset?view=graph-rest-beta)

    - [New] [MS Graph API samples](https://github.com/Azure-Samples/ActiveDirectory-B2C-MSGraph-PolicyAndKeysets) for User Flow, Custom Policies, and Key CRUD operations.

## August, 2019
- [New] Pass through an identity provider's access token in Azure AD B2C wiht [user flow](https://docs.microsoft.com/en-us/azure/active-directory-b2c/idp-pass-through-user-flow) and [custom policy](https://docs.microsoft.com/en-us/azure/active-directory-b2c/idp-pass-through-custom)

## May, 2019
- [New] [Azure AD admin roles for B2C are in public preview](https://docs.microsoft.com/en-us/azure/active-directory/users-groups-roles/directory-assign-admin-roles#b2c-user-flow-administrator)