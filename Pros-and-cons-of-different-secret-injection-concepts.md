# Init-container
Init-container request a token to the vault controller according to it’s “role” then unwrap that token and shares it on an emptyDir{} volume. This is pretty much what Kelsey did.

## Pro: 
* Completely transparent from the program container
* Does not need to keep running

## Cons:
* No renewal, unwrapped token will expire after TTL and clear out credentials (unless the main container is vault aware and can renew the token)
* Since no revocation on quit, leaked credentials until TTL expires.
* Can’t inject environment variable, only files


# Sidecar container
Starts at the same time as the main container and takes care of the renewal of the unwrapped token written by the init-container. 

## Pro:
* Completely transparent from the program container
* Can handle renewal and revocation on teardown with short TTL
* Can be updated independently from the main container
* On container crash, will restart and keep renewal on unwrapped token in the emptyDir{}

## Con:
* Can’t inject environment variable, only files
* Can only take care of renewal, secret injection needs to be done BEFORE the main container runs (hence init-container)

# Entrypoint wrapper
Instead of calling the normal main process from the docker container, call a wrapper program that will take care of vault/consul then fork the main process while monitoring it. Another fork or main process will take care of token renewal, revocation on teardown.

## Pro:
* Can inject file and also environment variable to the main program
* No additional container running (unless init-container used to inject the wrapper program)
* Renewal and revocation is active with short TTL
* No sharing of secrets on volumes (emptyDir{} or other)
* On container crash, either get a new token from the controller or used a cached on (emptyDir) and validate it’s still valid.

## Con: 
## Image running need to “extend” a base image container that wrapper program (unless we inject it with an init-container when using kubernetes)
