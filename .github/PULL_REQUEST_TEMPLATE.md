<!--
Please only send a pull request to branches which are currently supported: https://laravel.com/docs/releases#support-policy 

If you are unsure which branch your pull request should be sent to, please read: https://laravel.com/docs/contributions#which-branch

Pull requests without a descriptive title, thorough description, or tests will be closed.

In addition, please describe the benefit to end users; the reasons it does not break any existing features; how it makes building web applications easier, etc.
-->

## Security

- [ ] New or changed routes: auth middleware or explicit `public` + reason
- [ ] Request ids are loaded scoped to the caller's restaurant/owner
- [ ] Outbound calls: path params encoded, host allowlisted
- [ ] No secret or personal data in responses or logs; no raw HTML sink
- [ ] N/A: no route, auth, data access, response/log, outbound call or rendering change
