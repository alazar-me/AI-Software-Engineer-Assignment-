## What was the bug?

Client.request() did not refresh the OAuth token when oauth2_token was a dict.
As a result, no Authorization header was set.
due to this error when the code run it shows this error on the test result.
![alt text](image-1.png)

## Why did it happen?

The refresh logic only triggered when:

- oauth2_token was None, or
- oauth2_token was an OAuth2Token AND expired.

A dict is truthy and not an OAuth2Token, so neither condition triggered.
Therefore refresh_oauth2() was never called.

## Why does your fix solve it?

My fixing solution is: if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:
ensures refresh happens whenever the token is:

- None
- a dict
- expired

Only valid non-expired OAuth2Token instances bypass refresh.
This directly satisfies the intended behavior and existing tests.

## One realistic edge case not covered

If refresh_oauth2() itself failed due to late say network error
the client would silently continue without proper error handling.
