# ntn-accounts-sf-jde-sync-papi

MuleSoft Process API that syncs account data from Salesforce to JD Edwards (JDE). It receives an account payload, converts it to the JDE format and forwards it to the JDE System API (`ntn-accounts-sf-jde-sync-sapi`). If the sync fails, it sends an email alert.

| | |
|---|---|
| Mule runtime | 4.9.3 (minimum 4.8.0, Enterprise Edition) |
| Maven artifact | `com.ntn:ntn-accounts-sync-papi` (version in [pom.xml](pom.xml)) |
| API spec | [ntn-accounts-sync-papi.raml](src/main/resources/api/ntn-accounts-sync-papi.raml) (RAML 1.0) |

## How it works

```
Experience API ──POST /accounts──> this API ──POST /api/accounts──> JDE System API ──> JDE
                                      │
                                      └── on failure ──> SMTP email alert
```

1. `POST /accounts` is routed by APIkit to `sf-to-jdeFlow`.
2. [dataToJDE.dwl](src/main/resources/dwl/dataToJDE.dwl) transforms the payload:
   - Keeps only the code before the `-` in coded values (`"EAS-Eastern Region"` becomes `"EAS"`).
   - Upper-cases names and address fields, and splits `shippingStreet` into lines.
   - Reformats `phone` and `fax` as `(XXX)XXX-XXXX`.
   - Normalises `jdeAddressNumber`, `billToNumber` and `parentNumber` as numeric strings (removing commas from `billToNumber` and `parentNumber`).
   - Sets `advPriceAG` and `advPriceEMB` to `NO`, and `advPriceUCP` to `EMB`.
3. If `alphaName` is longer than 40 characters, nothing is sent to JDE. An alert email is sent and the response is a SOAP acknowledgement with `Ack: false`.
4. Otherwise the payload is posted to the JDE System API and its response is returned as XML. If the call fails, an alert email is sent and the error is propagated.

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/accounts` | Sync an account to JDE (`application/json`) |
| `GET` | `/health` | Health check |

The HTTP listener is mounted at `/*`, so there is no `/api` prefix.

`/health` currently returns a static placeholder response. It does not check the JDE System API or SMTP.

Sample request body: [post-account.json](src/main/resources/api/examples/request/post-account.json).

```powershell
curl.exe -X POST http://localhost:8082/accounts -H "Content-Type: application/json" -d "@src/main/resources/api/examples/request/post-account.json"
```

## Project layout

```
src/main/mule/
  global.xml               Listener, request, email and property configuration
  api.xml                  Main flow, APIkit router and error handling
  sf-to-jde-account.xml    Salesforce to JDE sync flow and email alert sub-flow
  common-service.xml       Retryable HTTP request sub-flow (not currently referenced)
src/main/resources/
  api/                     RAML specification, data types and examples
  dwl/                     DataWeave mappings
  properties/              Common and per-environment configuration
src/test/munit/            MUnit tests
```

## Configuration

The `env` system property selects the property files: `local`, `dev`, `uat` or `prod`.

| File | Contents |
|---|---|
| `properties/common.yaml` | Settings shared by all environments |
| `properties/<env>-properties.yaml` | Listener port, JDE System API host and path, SMTP host and recipients |
| `properties/<env>-secure-properties.yaml` | SMTP credentials (encrypted, Blowfish) |

The secure properties are decrypted with `encrypt.key`.

> **Security note:** a default value for `encrypt.key` is committed in [global.xml](src/main/mule/global.xml). It should be removed, supplied at deployment time as a protected property, and rotated.

## Running locally

Prerequisites:

- Anypoint Studio 7.x with a Mule 4.9 EE runtime, or Maven with a supported JDK
- Access to the Anypoint Exchange and MuleSoft Maven repositories, with credentials in your Maven `settings.xml`

In Anypoint Studio, import the project and add this VM argument to the run configuration:

```
-M-Denv=local
```

The API listens on port `8082` locally (`8081` in dev, UAT and prod). The local profile expects the JDE System API over HTTPS on port `8083`.

## Build and test

```powershell
mvn clean package -Denv=local
```

Run the MUnit tests with an HTML coverage report:

```powershell
mvn clean test -Denv=local
```

## Deployment

The dev, UAT and prod JDE System API hosts point to CloudHub. This repository has no deployment configuration in `pom.xml`, so deploy the packaged JAR through Runtime Manager and set `env` and `encrypt.key` as application properties.

UAT currently points to the **dev** JDE System API.
