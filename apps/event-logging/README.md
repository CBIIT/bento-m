# Bento Event Logging

Shared event models and Neo4j operations used by the auth and files services to record events such as logins and file downloads.

This folder is not a standalone service. [apps/auth](../auth) and [apps/files](../files) each link to it from `bento-event-logging`. Run `npm install` here before starting either of them.
