SteVe has a complete implementation of [OCPP 1.6 Security Whitepaper Edition 3](https://openchargealliance.org/wp-content/uploads/2023/11/OCPP-1.6-security-whitepaper-edition-3-2.zip), providing:

* **Security Profiles 0-3**: Unsecured, Basic Auth, Basic Auth with server TLS, and Mutual TLS (mTLS)
* **Certificate Management**: Certificate signing, installation, and deletion
* **Security Events**: Real-time security event logging and monitoring
* **Signed Firmware Updates**: Cryptographically signed firmware updates with certificate validation
* **Diagnostic Logs**: Secure log retrieval with configurable time ranges

This document describes how to configure SteVe to support the three OCPP 1.6 security profiles defined in the whitepaper.

## Security Profile Overview

### Profile 0: Unsecured Transport, no Auth
- **Transport**: HTTP or WebSocket (ws://)
- **Authentication**: None
- **Encryption**: None
- **Use Case**: Development, testing, closed networks. Not recommended for production.

### Profile 1: Unsecured Transport with Basic Authentication
- **Transport**: HTTP or WebSocket (ws://)
- **Authentication**: HTTP Basic Authentication + Charge Point Password
- **Encryption**: None
- **Use Case**: Private networks with additional authentication layer. Not recommended for production.

### Profile 2: TLS with Basic Authentication
- **Transport**: HTTPS or Secure WebSocket (wss://)
- **Authentication**: HTTP Basic Authentication + TLS Server Certificate
- **Encryption**: TLS 1.2 or higher
- **Use Case**: Production environments with server authentication

### Profile 3: TLS with Client-Side Certificates
- **Transport**: HTTPS or Secure WebSocket (wss://)
- **Authentication**: Mutual TLS (mTLS) with client certificates
- **Encryption**: TLS 1.2 or higher
- **Use Case**: High-security production environments


## General notes

SteVe implements all aspects and operations of the security paper.
The configuration of the station (i.e. which security profile a station is using) is the determining factor what kind of requirements and checks SteVe applies with regards to security profile decision.
However, the way SteVe is configured will have an affect on the profile(s) that are supported, as well.

The Charge Point details page has these two new fields to configure:

<img width="634" height="62" alt="Screenshot 2025-11-20 at 13 07 28" src="https://github.com/user-attachments/assets/5eb9a685-09a0-45cc-8a02-38e5b1f312b3" />

Security Profile menu lists all available options:

<img width="484" height="99" alt="Screenshot 2025-11-20 at 13 16 45" src="https://github.com/user-attachments/assets/98c8e93f-8be3-451e-96fb-505c058844d2" />

As default, all existing stations are migrated to use the profile 0. A password MUST be set for profiles 1 and 2.

The security profile is a per-station database setting. It is not configured through a global application property.

If you want to support profiles 2 and 3, one major operational decision relies on whether you are running SteVe standalone or behind a proxy:

* **Standalone:** SteVe itself MUST be configured accordingly to support TLS and mTLS.
* **Behind a proxy (or load balancer):** Assuming the proxy terminating TLS and SteVe just running on plain HTTP behind proxy, the proxy MUST be configured to do all certificate validation checks (outside of scope of this documentation). Moreover, the proxy MUST be configured to forward the client certificate to SteVe for it to do some additional business-related checks.

The following two configuration groups are introduced or extended. You need to change them and set values according to your setup and configuration.

### 1. Spring Boot Server SSL config

```yml
server:
  ssl:
    enabled: ${https.enabled}
    key-store-type:
    key-store: ${keystore.path}
    key-store-password: ${keystore.password}
    trust-store-type:
    trust-store:
    trust-store-password:
    enabled-protocols:
      - TLSv1.2
      - TLSv1.3
    ciphers:
    # or 'need' for strict security profile 3 (mTLS)
    client-auth: want
```

If you want to support profiles 2 and 3 and are not running SteVe behind a proxy or load balancer, these must be set. Essentially, these will give the application the capability to deal with certificates. `key-store`-prefixed parameters are necessary for profile 2 (i.e. the server certificates). `trust-store`-prefixed parameters are necessary for profile 3, additionally (i.e. client certificates).

If you are running SteVe behind a proxy or load balancer, the proxy or load balancer MUST be configured accordingly. The configuration above is not necessarily needed for profiles 2 and 3.

### 2. SteVe config

```yml
steve:
  ocpp:
    # OCPP 1.6 Security Profiles Configuration
    security:
      # See de.rwth.idsg.steve.service.CertificateValidator for documentation
      client-cert-header-from-proxy:

      # See de.rwth.idsg.steve.service.CertificateSigningServiceLocal for documentation
      csr-signing:
        provider:
        provider-local:
          certificate-validity-years: 1
          rsa:
            ca-certificate-pem:
            ca-key-pem:
            ca-chain-pem:
          ecdsa:
            ca-certificate-pem:
            ca-key-pem:
            ca-chain-pem:
```

- `client-cert-header-from-proxy`: If you want to support profile 3 (mTLS) and run the app in a setup with reverse proxy (or other components in front of the communication chain) where you terminate TLS, these components need proper and complete configuration regarding mTLS. They MUST validate all aspects of the client cert. Moreover, they MUST be configured to forward the client cert as header to us, because we need to check 2 extra attributes: O (organizationName) of the cert subject has to match CpoName config of the station. CN (commonName) of the cert subject field has to match the serial number of the station. This parameter defines the custom header under which the cert will be forwarded to us from a reverse proxy or load balancer.
- `csr-signing.provider`: Set to `local` to enable local handling of `SignCertificate.req`. If unset, the certificate signing service is disabled.
- `certificate-validity-years`: Required for `provider: local`. Defines the validity time period when creating new charge point certificates. The resulting validity is capped by the CA certificate validity.
- `rsa` / `ecdsa`: Concrete issuer sections for making RSA and ECDSA signing CA material available. At least one issuer must be configured.
- `rsa.ca-certificate-pem` / `ecdsa.ca-certificate-pem`: PEM file containing the CA certificate used by this issuer.
- `rsa.ca-key-pem` / `ecdsa.ca-key-pem`: PEM file containing the private key matching this issuer certificate.
- `rsa.ca-chain-pem` / `ecdsa.ca-chain-pem`: Optional PEM bundle sent as issuer chain. If set, the order must be signing CA certificate -> intermediate CA(s) -> root CA. If omitted, only this issuer's `ca-certificate-pem` is sent as issuer chain.

The local CSR signing service can use either an RSA CA or an EC/ECDSA CA. Configure one issuer for simple deployments, or configure multiple issuers when both key types must be available concurrently. If multiple issuers are configured, **_the current default selection chooses the issuer with the same key family as the CSR public key_**. This selection point is intentionally centralized in `CertificateSigningServiceLocal#selectIssuer` so deployments can replace it with station-capability based policy.


## Profile 0: Unsecured Transport, no Auth

No config YML changes necessary, if all stations will be using this.

**WebSocket URL**: `ws://your-server:8080/steve/websocket/CentralSystemService/{chargePointId}`


## Profile 1: Unsecured Transport with Basic Authentication

No config YML changes necessary.

The station MUST be configured to use profile 1 in SteVe (see screenshots above) with an auth password in database.

**WebSocket URL**: `ws://your-server:8080/steve/websocket/CentralSystemService/{chargePointId}`

The WebSocket connection request MUST have the following header:

`AUTHORIZATION: Basic <Base64 encoded(<ChargePointId>:<AuthorizationKey>)>`


## Profile 2: TLS with Basic Authentication

One of the both:

### a) When running Steve standalone:

```bash
# Create server keystore with self-signed certificate (for testing)
keytool -genkeypair -alias steve-server \
  -keyalg RSA -keysize 2048 -validity 365 \
  -keystore server-keystore.jks \
  -storepass changeit \
  -dname "CN=steve.example.com, OU=SteVe, O=Example, L=City, ST=State, C=US"

# OR: Import existing certificate and private key
# (Use openssl to convert PEM to PKCS12, then import to JKS)
```

```yml
# only relevant parts are shown
server:
  ssl:
    enabled: true
    key-store-type: JKS
    key-store: /opt/steve/certs/server-keystore.jks
    key-store-password: changeit
    enabled-protocols:
      - TLSv1.2
      - TLSv1.3
```

### b) When running Steve behind proxy:

Configure the proxy to support server certificates and terminate TLS.

--

The station MUST be configured to use profile 2 in SteVe (see screenshots above) with an auth password in database.

**WebSocket URL**: `wss://your-server:8080/steve/websocket/CentralSystemService/{chargePointId}`

The WebSocket connection request MUST have the following header:

`AUTHORIZATION: Basic <Base64 encoded(<ChargePointId>:<AuthorizationKey>)>`

Charge points must trust the server certificate. Install the CA certificate or server certificate on charge points.


## Profile 3: TLS with Client-Side Certificates

One of the both:

### a) When running Steve standalone:

```bash
# Create server keystore with self-signed certificate (for testing)
keytool -genkeypair -alias steve-server \
  -keyalg RSA -keysize 2048 -validity 365 \
  -keystore server-keystore.jks \
  -storepass changeit \
  -dname "CN=steve.example.com, OU=SteVe, O=Example, L=City, ST=State, C=US"

# OR: Import existing certificate and private key
# (Use openssl to convert PEM to PKCS12, then import to JKS)

# Import CA certificate of the station to truststore
keytool -import -trustcacerts -alias ca-cert \
  -file ca-cert.pem \
  -keystore truststore.jks \
  -storepass changeit -noprompt
```

```yml
# only relevant parts are shown
server:
  ssl:
    enabled: true
    key-store-type: JKS
    key-store: /opt/steve/certs/server-keystore.jks
    key-store-password: changeit
    trust-store-type: JKS
    trust-store: /opt/steve/certs/truststore.jks
    trust-store-password: changeit
    enabled-protocols:
      - TLSv1.2
      - TLSv1.3
    ciphers:
    client-auth: need
```

### b) When running Steve behind proxy:

Configure the proxy to support server AND client certificates and terminate TLS.

Configure the proxy to forward the client cert under some custom header (e.g. `X-Client-Cert`)

Configure SteVe for the awareness of header by setting:

```yml
# only relevant parts are shown
steve:
  ocpp:
    security:
      client-cert-header-from-proxy: "X-Client-Cert"
```

--

The station MUST be configured to use profile 3 in SteVe (see screenshots above).

**WebSocket URL**: `wss://your-server:8080/steve/websocket/CentralSystemService/{chargePointId}`

Charge points must trust the server certificate. Install the CA certificate or server certificate on charge points.


## Local CSR signing for SignCertificate.req

Local CSR signing is configured independently from `server.ssl`. This means SteVe can run behind a TLS proxy and still use local PEM CA material to process `SignCertificate.req`.

```yml
# only relevant parts are shown
steve:
  ocpp:
    security:
      csr-signing:
        provider: local
        provider-local:
          certificate-validity-years: 1
          rsa:
            ca-certificate-pem: /opt/steve/certs/csr-signing-rsa-ca-cert.pem
            ca-key-pem: /opt/steve/certs/csr-signing-rsa-ca-key.pem
            ca-chain-pem: /opt/steve/certs/csr-signing-rsa-ca-chain.pem
          ecdsa:
            ca-certificate-pem: /opt/steve/certs/csr-signing-ecdsa-ca-cert.pem
            ca-key-pem: /opt/steve/certs/csr-signing-ecdsa-ca-key.pem
            ca-chain-pem: /opt/steve/certs/csr-signing-ecdsa-ca-chain.pem
```

The local signer validates the CSR signature, checks the charge point certificate subject against the station registration, enforces RSA >= 2048 bit and EC >= 224 bit CSR keys, issues a client-auth certificate, stores it, and sends `CertificateSigned.req` to the station.

The issued certificate contains the public key from the CSR. The configured CA key determines the certificate signature algorithm: RSA CAs use RSA-PSS (`SHA256withRSAandMGF1`) and EC CAs use ECDSA (`SHA256withECDSA`). This follows the OCPP 1.6 security whitepaper recommendation that certificate authority signing should use RSA-PSS or ECDSA.

For quick test CA generation:

```bash
# RSA CA
openssl req -x509 -newkey rsa:2048 -sha256 -days 3650 -nodes \
  -keyout csr-signing-rsa-ca-key.pem \
  -out csr-signing-rsa-ca-cert.pem \
  -subj "/CN=SteVe CSR Signing CA/O=SteVe/OU=OCPP/C=DE" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign,digitalSignature"

# ECDSA CA
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -sha256 -days 3650 -nodes \
  -keyout csr-signing-ecdsa-ca-key.pem \
  -out csr-signing-ecdsa-ca-cert.pem \
  -subj "/CN=SteVe ECDSA CSR Signing CA/O=SteVe/OU=OCPP/C=DE" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign,digitalSignature"
```

---

## Testing TLS Configuration

### Test Server Certificate with OpenSSL

```bash
# Test TLS connection
openssl s_client -connect steve.example.com:8443 -showcerts

# Test with client certificate
openssl s_client -connect steve.example.com:8443 \
  -cert client-cp001-cert.pem -key client-cp001-key.pem
```

### Test WebSocket Connection

```bash
# Install wscat: npm install -g wscat

# Test Profile 2 (wss://)
wscat -c "wss://steve.example.com:8443/steve/websocket/CentralSystemService/CP001"

# Test Profile 3 (wss:// with client cert)
wscat -c "wss://steve.example.com:8443/steve/websocket/CentralSystemService/CP001" \
  --cert client-cp001.p12 --passphrase changeit
```
