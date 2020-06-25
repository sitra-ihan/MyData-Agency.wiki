Services are data sources that expose an API for fetching user's personal data.

By registering personal data services to MyData Agency, the identity holder (user) is able to control access to the data via consent credentials. Towards the data source, MyData Agency acts as a proxy for authenticating the consent and proxying the data from the service to the organization.

In order to register a service, it needs to be supported by the MyData Agency. In the future there can be generic service integrations, that enable more scalable integration capabilities.

Requirements for registering a service:
- Consent schema – defines which consent schema that can be used with the service (this feature will be deprecated in the future)
- Tag / [MAC](https://en.wikipedia.org/wiki/Message_authentication_code) – a code to verify the integrity of the message
- Authentication information of the service – authentication is service specific and may require a callback

![Services](uploads/9e5e0cf3140b0d8bc16c965e799807eb/Services.png)
![Register_service](uploads/cde331a58ba65b7b5f951d04dde4bbff/Register_service.png)
