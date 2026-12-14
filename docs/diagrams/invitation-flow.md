# Invitation Flow

Only a hash of the link's token is saved, so a database leak does not leak
working links. The token is after `#` in the link, so the browser never sends
it to a server and it stays out of server logs.

```mermaid
sequenceDiagram
    actor Owner as Owner or Admin
    participant App as TaskFlow
    actor Guest
    Owner->>App: Invite guest@example.com with a role
    App->>App: Save token hash, valid 7 days
    App-->>Owner: Show link (and email it if SMTP is set)
    Guest->>App: Open link, sign in or sign up
    App->>App: Check: not used, not expired, not revoked
    App-->>Guest: Joined the workspace with the role
```

## Rules

- The link works **once** and is valid for **7 days**.
- **Resend** makes a new link and the old link stops working.
- Owners and admins can **revoke** a pending invitation.
- An Admin cannot invite an Admin or an Owner.
- The answer is the same for addresses with and without an account, so nobody
  can test which emails are registered.
- A guest without an account can sign up from the sign-in page. The email
  address from the invitation is filled in.
- After sign-in or sign-up, the guest joins at once. No second click.
- If the email server is not working, the inviter sees this and gets the link
  to send it another way.
