# Keycloak 2FA Email Authenticator

A Keycloak Authentication Provider for two-factor authentication (2FA) via email OTP, delivered over Keycloak SMTP.

[![Java Version](https://img.shields.io/badge/Java-17-orange.svg)](https://adoptium.net/)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)

> ### About this fork
>
> A trimmed build of [mesutpiskin/keycloak-2fa-email-authenticator](https://github.com/mesutpiskin/keycloak-2fa-email-authenticator) v26.4.3, for an estate that runs several Keycloak versions on a Java 17 runtime. Two changes:
>
> - **Java 17, built against Keycloak 25.0.2.** The upstream releases are Java 21 bytecode built per Keycloak version, so the oldest servers here refuse them. The source uses no Java 21 language features, so targeting 17 costs nothing, and compiling against the oldest Keycloak in use lets one jar cover 25.0.2 through 26.6.4.
> - **Keycloak SMTP only.** The SendGrid, AWS SES and Mailgun senders are gone, along with the SendGrid and AWS SDKs and the fifteen provider configuration fields. Codes go out over the realm's own SMTP settings.
>
> Everything else is upstream. The authenticator, conditional authenticator, required action and credential provider keep their ids, and the code length, TTL, resend cooldown, max attempts, masked email, skip setup and simulation settings behave exactly as documented upstream.
>
> **Download:** [v26.4.3 — Keycloak 25.0.2, Java 17](https://github.com/yusirdemir/keycloak-2fa-email-authenticator/releases/latest) · or build your own with `mvn package`
>
> For hosted email providers, the newest Keycloak, or anything else, use upstream — it is actively maintained and this is not.

## Documentation

Full documentation — installation, configuration, template customization, and contribution guide — is available at:

**https://mesutpiskin.github.io/keycloak-2fa-email-authenticator/**

## Highlights

- Email OTP login for Keycloak browser flows
- Configurable code length, TTL, resend cooldown, and max attempts
- Optional **masked email display** on the OTP form for better UX after the code is sent
- Email delivery over the realm's Keycloak SMTP configuration

## Quick Start

The easiest way to get the JAR is via Maven Central. Use the version matching your Keycloak installation:

**Maven:**
```xml
<dependency>
  <groupId>io.github.mesutpiskin</groupId>
  <artifactId>keycloak-2fa-email-authenticator</artifactId>
  <version>26.3.0-KC26.6.1</version>
</dependency>
```

**Gradle:**
```groovy
implementation 'io.github.mesutpiskin:keycloak-2fa-email-authenticator:26.3.0-KC26.6.1'
```

> Version format: `<plugin-version>-KC<keycloak-version>` — all versions on [Maven Central](https://central.sonatype.com/artifact/io.github.mesutpiskin/keycloak-2fa-email-authenticator).

## Contributing

Contributions are welcome — bug reports, feature requests, translations, and pull requests. Please open an issue first for significant changes.

## Sponsor

This project is developed and maintained voluntarily.
If you'd like to support it, donations go to [KACUV](https://kacuv.org/en/) —
a non-profit supporting children in need.

[![Donate](https://img.shields.io/badge/Donate-KACUV-blue)](https://kacuv.org/en/)

## License

Licensed under the [Apache License 2.0](LICENSE).
