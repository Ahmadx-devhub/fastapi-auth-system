"# Fastapi-The-Complete-Course"

## Before running the app

Set a unique signing key in the environment of every API worker. Use the same value across workers for one deployment. For a temporary local session run this in Bash before starting the server.

```bash
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
```

Keep the value outside Git. Changing it signs everyone out. Back up any existing local SQLite data outside the checkout before pulling updates.

Course and code created by: Eric Roby

Public registration always assigns the user role. Admin privileges must be provisioned separately. Review existing privileged accounts before using an old database.
