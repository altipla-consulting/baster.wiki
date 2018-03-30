
LetsEncrypt (aka. ACME for the protocol name) support only needs your email. The email will be used to signup for LetsEncrypt (if needed) so they can send any important notifications to you.

```hcl
acme {
  email = "foo@example.com"
}
```

You can also configure the staging server instead of the real one to emit test certificates to try the system before commiting to the production quota of 7certificates/week per hostname.

```hcl
acme {
  email = "foo@example.com"
  staging = true
}
```