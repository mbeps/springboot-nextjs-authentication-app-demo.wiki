# **Next.JS & Spring Boot OAuth System Wiki**

A modern full-stack OAuth 2.0 authentication application built with Next.js 15 and Spring Boot 3.5.6. This repository focuses on the **Backend API** and **Next.js Frontend**, which integrate with an external **Auth Service** dependency.

## Architecture Highlights
- **External Auth Service**: All identity logic, OAuth2 flows, and JWT signing are delegated to the [springboot-authentication-service](https://github.com/mbeps/springboot-authentication-service).
- **Stateless Backend**: The API backend (port 8080) stores no user data or sessions. It verifies RS256 JWTs using an RSA public key fetched from the Auth Service's JWKS endpoint.
- **Secure Frontend**: Next.js 15 (port 3000) using `httpOnly` cookies for session management and automatic token refresh interceptors.
- **Asymmetric Signing (RS256)**: Only the identity provider (Auth Service) can sign tokens (private key); all other services only verify them (public key).


## External Documentation
- [**Auth Service Details**](https://github.com/mbeps/springboot-authentication-service) — Implementation details of the identity provider.

# Features

## Authentication and Authorisation
- **Dynamic OAuth Provider Support**: GitHub and Entra ID selected at runtime.
- **Provider Discovery**: Frontend dynamically renders buttons based on `/api/auth/providers`.
- **Automatic Token Refresh**: Transparent session maintenance via refresh tokens.

## Security
- **RS256 Signing**: Industry-standard asymmetric cryptography.
- **Secure HTTP-Only Cookies**: Mitigation against XSS token theft.
- **JWKS Endpoint**: Dynamic public key distribution.

# Requirements
- Node.js 22+
- Java 21+
- [**Auth Service**](https://github.com/mbeps/springboot-authentication-service) running on reachable URL (default :8081).
