This document will grow to include details useful for those wishing to run a CA with Boulder.
# THIS DOCUMENT IS A DRAFT

## Outline
1. Security Contexts
1. Inter-Process Communication
1. Distributed Validation Authorities
1. Database Permissions
1. OCSP

### Security Contexts
Spread the different Boulder components into appropriate security contexts, and apply restrictive firewall rules.

### Inter-Process Communication
Use AMQPS (AMQP over TLS) for all internal communication. Each Boulder instance should have only its' own AMQP account information, and each account should be restricted to writing to only the necessary topics.

### Distributed Validation Authorities
The VA is designed to be run in multiple locations, to test multiple paths to validate domains. 

You should configure an appropriate voting quorum in the RA based on your performance metrics. For example, if you have 4 VAs, you may want to hear positive answers from 3 and no negative answers before issuing.

## Database Permissions
Each Boulder process requiring DB access should do so with its' own DB account information, and each account should be restricted to the minimum permissions required.

## OCSP
Run the OCSP Updater tool regularly, and from an appropriate security context.