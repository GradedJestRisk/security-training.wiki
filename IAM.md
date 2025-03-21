Identity and Authorization Management (IAM)

## Concepts


role provider

resource: data available over REST
- public : available to anyone (you may want to add quota nevertheless, using API KEY)
- private : not available to anyone, user-specific

resource provider: 

client: application
- internal : inside your organization IS, whom you can trust
- external : outside your organization IS, whom you can't trust by default, so internal client won't enable access external client to access private resources unless the user has consented to
 

4 mains concepts :
* identity: tell people apart, put a name on them (usually an identifier)
* authentication : ask people to prove they are the one they pretend, eg. showing your passport
* authorization : suppose they are who they pretend to be be, are they allowed to do such action ? eg. are you in the guest list ? if no, deny the entry to the private party downstairs. if yes, give them a wristband
* accountability : suppose they are who they pretend to be be, and they allowed to do such action, what have they actually done eg. registering the guest arrival, and its drink, in the party. It is useful to prevent identity abuse, and revoke access.

Role:
- user: the actual human who want to access resource, throught a client, provided by the resource provider
  - named "resource owner" in OAuth2
- developer : the human who will implement the resource provider (application) and link it to the resource provider (application)
   - named "consumer" in OAuth2
- resource provider: not a human, application, providing resources, eg an REST API
   - named "resource server" in Oauth2
- identity provider: not a human, application, providing authentication
   - named "Authorization Server" in Oauth2
- client: not a human, application, who want to access resources in behalf of the user 

* authentication scheme

* authentication flow
* federated identity management:  linking a person's electronic identity and attributes, stored across multiple distinct identity management 
systems

* single sign-on (SSO): an authentication scheme that allows a user to log in with a single ID and password to any of several related, yet independent, software systems. SSO is a subset of federated identity management

* access delegation: enable users to grant websites or applications access to their information on other websites, without giving them the password

[Source](https://blog.octo.com/securiser-une-api-rest-tout-ce-quil-faut-savoir/)

## Standard

OAuth2 - Open Auth(orization) 2 : Rights delegation management - A user consents that an application (not in his browser/desktop) may access private resources on its behalf, eg. a web-based mail agregator will access the user multiple accounts on Google, Yahoo (which user different IDP)

OIDC - O(pen) Id(entity) C(onnect) : Identity management

## Oauth2

Concepts:
- Client
- Resource Server
- Resource Owner
- Authorization Server
- Scope 
- Consumer
- Token 