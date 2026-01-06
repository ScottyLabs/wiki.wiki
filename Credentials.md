## Hashicorp Vault

### UI Login
 
You can login to the [vault](https://secrets.scottylabs.org/ui/vault/auth?with=oidc)
by pressing the "Sign in with OIDC Provider" button with Method "oidc". Press "ScottyLabs" listed under "Secrets Engines" and navigate to the file you have permissions to access in your team's folder to view the secrets.

### CLI 

Script example: https://github.com/ScottyLabs/cmumaps/blob/main/scripts/vault-pull.sh. (Note: replace with ScottyStack script when it is ready)


Replace tedious copy and pasting with a single CLI command!
## VaultWarden

Use [VaultWarden](https://vault.scottylabs.org/#/vault?organizationId=3ef62a20-29b9-4a0f-a745-50a8e6dc13ea) for storing login credentials  that need to be accessed by leadership.

### Permission

**Owner**: [[ops+vault@scottylabs.org](mailto:ops+vault@scottylabs.org)](mailto:ops+vault@scottylabs.org)

**Admin**: Exec + Head of DevOps

**User**: Leadership

### Root

Navigate to http://vault.scottylabs.org/admin and use the admin token from Railway. 

In the Users tab, click on the organization to set permission. (I know it is not intuitive… 💀)

### Implementation Details

Probably hosted in a CMU VM now... The previous mailing service is broken... Ask @ap-1 lol

## Bitwarden

Use [BitWarden](https://vault.bitwarden.com/) for storing login credentials that will only be accessed by the Director of ScottyLabs, Director of Technology, and the Head of DevOps.

The passwords to Bitwarden is meant to be stored locally in these individuals’ own password manager and may not be updated without updating all relevant people.
