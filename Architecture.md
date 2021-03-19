# Architecture and Design

attack_tree_modeler (atm) will be composed of two primary components: an API web server and a (primarily) client-driven front-end.

A core goal of this service is to be easily deployable locally, and as such the API and front-end will share an underlying web server.

The project will be written in Rust using the rocket web framework. The front-end will initially not make use of any specific framework other than server-side templates (e.g. jinja2).

## API Service

The API will be described using OpenAPI v3. The API should be considered the "true" state of projects. The client makes persistent changes only by hitting relevant endpoints.

**Web Framework:** https://rocket.rs/

**Database:** To back the API service, we'll use a SQL-based DB (MySQL).

**Deployment Model:** Containerized via Docker. Deployed directly on AWS EC2 with an AWS Elastic Load Balancer to terminate HTTPs.

### Logical Relationships

TBD


## Web Frontend

TBD