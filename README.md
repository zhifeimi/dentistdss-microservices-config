# DentistDSS shared configuration

This repository is reserved for non-secret shared Spring Cloud Config values.
It is currently empty by design.

The homelab deployment uses the native Config Server backend and mounts
`deploy/config` from the `dentistdss-microservices` repository. That removes a
runtime dependency on GitHub and keeps deployment configuration versioned with
the Compose manifest.

Do not commit passwords, API keys, OAuth client secrets, JWT keys, private
hostnames, or patient data here. Production secrets belong in the protected
GitHub `homelab-production` environment and the homelab secret store.
