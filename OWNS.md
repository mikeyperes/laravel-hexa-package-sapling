# What this package owns

The connection to Sapling, the outside service that gives us AI-text checks.

- `api.sapling.ai`: the service's own address; only this package sends requests to it.

## How to call it

- Call `hexa_package_sapling\Services\SaplingService`: AI-text checks from Sapling.
