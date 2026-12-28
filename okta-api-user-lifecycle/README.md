# Okta API User Lifecycle with Postman

I used Postman and the Okta Users API to read and bulk-create users in my Okta org, using scoped OAuth 2.0 access tokens instead of an API token.

## Why I built this
In real IAM work, accounts are rarely created one at a time by hand. I wanted to practice creating users through the API the way an HR-driven onboarding process would, while staying within Okta's rate limits.

## Environment
- **Okta:** Integrator Free Plan org
- **Postman:** a collection with OAuth 2.0 (Authorization Code with PKCE), on Postman's free plan
- **Scopes granted:** `okta.users.read`, `okta.users.manage`

## What I did
1. Created an OIDC app in Okta and granted only the two Okta API scopes I needed.
2. Set up OAuth 2.0 once at the collection level so every request reused the same token.
3. Called `GET /api/v1/users` and added tests for the status code and response shape.
4. Wrote a 15-user list (5 Sales, 5 IT, 5 Finance) and created the users with `POST /api/v1/users?activate=true` through the Collection Runner, with a 500 ms delay between requests.
5. Logged `X-Rate-Limit-Remaining` and `X-Rate-Limit-Reset` on every request.
6. Checked the users in Okta and searched them by department through the API (`search=profile.department eq "Sales"` returned all 5 Sales users).

## Results
| Check | Result |
| --- | --- |
| Users created | 15/15 |
| Users activated | 9/15 (6 left Staged by the free plan's user limit) |
| Tests passed | 18/30 (all 12 failures were the 403 limit error) |
| Rate limit | Started at 299 remaining, dropped by one per call, reset about one minute later |
| 429 errors | 0 |

## Security decisions
- I used scoped OAuth 2.0 tokens instead of an SSWS API token, so the token can only do what its scopes and my admin role allow.
- I kept the client secret, the test password, and my email in a Postman environment and didn't export it. Only the collection is in this repo.
- Before uploading the collection, I searched the exported file for tokens, secrets, and my org URL, and replaced anything real with variables.
- The test users use `example.com` usernames, and the sample CSV in this repo has no passwords.

## What broke and how I fixed it
- **Postman's free plan blocked CSV data files in the Collection Runner.** I moved the user list into a pre-request script and used `pm.info.iteration` to pick the next user on each run, with Iterations set to 15.
- **400: "In a free org, the email and secondary email domain must match the email domain of the org creator."** I kept `example.com` for each user's login and gave each user a plus-tagged version of my own email (`me+ava.brooks@mydomain.com`).
- **400: "Password requirements were not met."** The password met the policy, but my Postman Vault reference wasn't filling in, so Okta got placeholder text. I stored the test password as a regular environment variable and set it from the pre-request script instead.
- **401 Unauthorized.** My access token had expired (they last about an hour). I got a new token and reran.
- **403: `user_activation_failure_due_to_limit`.** My Integrator Free Plan org allows 10 active users, counting my admin account. Okta still created users 10–15 but left them Staged. This was a good reminder to check a tenant's license limits before a bulk load.

## What I learned
- Okta API scopes like `okta.users.manage` come from the org authorization server (`/oauth2/v1/`), not a custom one.
- Rate-limit headers make it easy to see how much room is left before a 429. With a 500 ms delay, I stayed far under the limit.
- An API can return a 403 and still partly do the work. The users were created even though activation failed, so I always check the actual state in the admin console instead of trusting the status code alone.

## Files
- `okta-api-user-lifecycle.postman_collection.json`: the Postman collection (no secrets)
- `sample-users.csv`: the test user data, with passwords removed
- `screenshots/`: screenshots with the org URL and emails blurred

## Resources
- [Okta: Set up Okta for OAuth API access](https://developer.okta.com/docs/guides/set-up-oauth-api/main/)
- [Okta: Test the REST APIs with Postman](https://developer.okta.com/docs/reference/rest/)
- [Okta: Monitor and troubleshoot rate limits](https://developer.okta.com/docs/reference/rl2-monitor/)
- [Okta: Implement OAuth for Okta with a service app](https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/) (the approach I'd use in production)

## Next
These users are the starting point for my Okta joiner, mover, leaver project, where group rules assign apps by department. The 6 Staged users will be useful for testing pre-hire accounts.
