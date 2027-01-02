# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## plugins

- `neat-cancellation-insurance-subscription` — automatic Neat policy subscription at deposit payment: queue, retries, guest price = premium + margin, timeouts and breaker. Code: `server/src/plugins/neat/subscriptionRunner.js`, `server/src/plugins/neat/pricing.js`.
