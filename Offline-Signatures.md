Offline signatures are used in case when the mobile device is not connected to the internet. A related online web application can generate a QR code which is scanned by the mobile device and an offline authorization code is generated. The authorization code can be rewritten into the web application which performs online  code verification against PowerAuth server.

The following endpoints are available for offline signatures:

1. Generating personalized offline signatures
SOAP method: [createPersonalizedOfflineSignaturePayload](./SOAP-Service-Methods#method-createpersonalizedofflinesignaturepayload)

2. Generating non-personalized offline signatures
SOAP method: [createNonPersonalizedOfflineSignaturePayload](./SOAP-Service-Methods#method-createpersonalizedofflinesignaturepayload)

3. Verifying offline signatures
SOAP method: [verifyOfflineSignature](./SOAP-Service-Methods#method-verifyofflinesignature)