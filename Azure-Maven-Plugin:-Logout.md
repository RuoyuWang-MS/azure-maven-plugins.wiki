## `azure:logout`
- This goal will remove all [authentication refresh tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-id-and-access-tokens#refresh-tokens) from your machine, the current active subscription will also be removed, so next time you need to specify active subscription again after `azure:login`.
 
 > Note: <br> - The active subscription saved at `$HOME/azure-secret.json` will be deleted by execute goal *azure:logout*.