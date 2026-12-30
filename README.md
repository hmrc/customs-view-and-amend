# customs-view-and-amend

## About
This public-facing microservice is part of the CDS Reimbursements digital service. It provides an HTML UI for traders to view the progress and status of the claims they have submitted, and to upload further supporting documents to an open claim. It is designed to work in tandem with the [cds-reimbursement-claim](https://github.com/hmrc/cds-reimbursement-claim) back-end service.

Claims are made using the [cds-reimbursement-claim-frontend](https://github.com/hmrc/cds-reimbursement-claim-frontend) service, for:
 - overpayments for import charges, these include Customs Duties, Excise Duties, Countervailing Duties and specific other customs duties (NDRC claims)
 - rejected goods, if the import is rejected as the goods are damaged, defective, or not according to contract (NDRC claims)
 - security deposits (SCTY claims)

This service lets the user:
 - see their claims grouped as in progress, needing more information and closed
 - search for a claim by case number or declaration ID (MRN or entry number)
 - view the details of a claim
 - upload supporting documents for a claim that needs more information

The service is available at <https://www.tax.service.gov.uk/claim-back-import-duty-vat/claims-status>. To use it, users need a [Government Gateway login](https://www.gov.uk/log-in-register-hmrc-online-services) and a [Customs Declaration Service subscription](https://www.gov.uk/guidance/get-access-to-the-customs-declaration-service).

| Key                             | Value                                                                                                                                         |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Digital service                 | CDS Reimbursements                                                                                                                            |
| Local port                      | `9399`                                                                                                                                        |
| Base path                       | `/claim-back-import-duty-vat/claims-status`                                                                                                   |
| Back-end                        | [cds-reimbursement-claim](https://github.com/hmrc/cds-reimbursement-claim) (port `7501`)                                                      |
| Acceptance tests                | [customs-view-and-amend-acceptance-tests](https://github.com/hmrc/customs-view-and-amend-acceptance-tests)                                    |
| Performance tests               | [customs-view-and-amend-performance-tests](https://github.com/hmrc/customs-view-and-amend-performance-tests)                                   |
| Stubs used in Local and Staging | [cds-reimbursement-claim-stubs](https://github.com/hmrc/cds-reimbursement-claim-stubs) (port `7502`, also stands in for `customs-data-store`) |

This service calls the following services:
 - [cds-reimbursement-claim](https://github.com/hmrc/cds-reimbursement-claim) for:
   - the claims list (TPI01)
   - claim details (TPI02)
   - the XI EORI (SUB09)
   - document submission (DEC64)
 - [customs-data-store](https://github.com/hmrc/customs-data-store) for the user's verified email address and company information
 - auth, for authenticating and authorising users
 - [upload-customs-documents-frontend](https://github.com/hmrc/upload-customs-documents-frontend) for uploading the evidence

## How to Run this Service

### Prerequisites
 - [Java 21](https://adoptium.net/)
 - [sbt](https://www.scala-sbt.org/)
 - MongoDB running on `localhost:27017`
 - [Service Manager (sm2)](https://github.com/hmrc/sm2)

Use [Service Manager](#service-manager-profiles) to start all the services that this service depends on:

```bash
sm2 --start CDSRC_ALL
```

### Running the service locally
To run this service from source (for example, to test your own changes), stop the instance started by Service Manager and run it with sbt:

```bash
sm2 --stop CUSTOMS_VIEW_AND_AMEND
sbt run
```

To include the test-only routes (needed by the acceptance tests):

```bash
sbt "run -Dplay.http.router=testOnlyDoNotUseInAppConf.Routes"
```

The service starts on port `9399`. To access it, [sign in through the auth login stub](#enrolment-required). You will then be redirected to http://localhost:9399/claim-back-import-duty-vat/claims-status.

## How to Test this Service

### Local

#### Unit tests
```bash
sbt test
```

To run the unit tests with a coverage report:

```bash
sbt clean coverage test coverageReport
```

#### Pre-push check
Before pushing to GitHub, check that all files are formatted correctly and that all the tests pass:

```bash
sbt scalafmtCheckAll scalafmtSbtCheck clean coverage test coverageReport
```

For more on formatting, see [Scalafmt](#scalafmt).

#### Acceptance tests (smoke and regression)
The acceptance tests for this service are in [customs-view-and-amend-acceptance-tests](https://github.com/hmrc/customs-view-and-amend-acceptance-tests). They cover both this service and [cds-reimbursement-claim](https://github.com/hmrc/cds-reimbursement-claim):
 - smoke tests: `./run_e2e.sh`
 - regression tests: `./run_acceptance.sh` (the browser and environment can be passed as arguments, e.g. `./run_acceptance.sh firefox staging`)

The regression tests run automatically on Jenkins after changes to this service. Accessibility and ZAP tests run as part of the same Jenkins job. For how to run the tests and which environments they run against, see the [README](https://github.com/hmrc/customs-view-and-amend-acceptance-tests#how-to-run-the-tests).

#### Performance tests
The performance tests for this service are in [customs-view-and-amend-performance-tests](https://github.com/hmrc/customs-view-and-amend-performance-tests). For how to run them, and which environments they run against, see the README in that repository.

### Manual Testing in QA and Staging
After the [deployment pipeline](#jenkins-pipeline) and the acceptance tests have completed successfully, test the service manually in the QA and/or Staging environments. For details see [Manual Testing in QA and Staging](https://github.com/hmrc/customs-view-and-amend-acceptance-tests#manual-testing-in-qa-and-staging).

| Environment | Service URL                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------|
| Local       | [Open the service in Local](http://localhost:9949/auth-login-stub/gg-sign-in)                    |
| QA          | [Open the service in QA](https://www.qa.tax.service.gov.uk/auth-login-stub/gg-sign-in)           |
| Staging     | [Open the service in Staging](https://www.staging.tax.service.gov.uk/auth-login-stub/gg-sign-in) |

> **Note:** QA uses real upstream services, so the acceptance tests are **not** run against QA and it must be checked manually. Before testing in QA, make sure that the EORI number you use has a valid CDS subscription.

## Service Catalogue
- [customs-view-and-amend in the MDTP Catalogue](https://catalogue.tax.service.gov.uk/repositories/customs-view-and-amend)

## Jenkins Pipeline
- Front End Build and Deployment Pipeline
  - [Build pipeline](https://build.tax.service.gov.uk/job/BordersAndTradeLiveServices/job/CDSReimbursements/job/customs-view-and-amend/)
  - [Deployment pipeline](https://build.tax.service.gov.uk/job/BordersAndTradeLiveServices/job/CDSReimbursements/job/customs-view-and-amend-pipeline/)
- The acceptance test Jenkins job (smoke and regression) is listed in the [customs-view-and-amend-acceptance-tests README](https://github.com/hmrc/customs-view-and-amend-acceptance-tests#jenkins-builds).
- The performance test Jenkins jobs are listed in the [customs-view-and-amend-performance-tests README](https://github.com/hmrc/customs-view-and-amend-performance-tests).

## Service Manager Profiles
These profiles are defined in [service-manager-config](https://github.com/hmrc/service-manager-config).

| Profile                      | Use                                                                                                                                | Services started                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CDSRC_ALL`                  | Running and developing this service locally, and running the [acceptance tests](https://github.com/hmrc/customs-view-and-amend-acceptance-tests#how-to-run-the-tests). Starts all CDS Reimbursements services and their dependencies | `CUSTOMS_VIEW_AND_AMEND`, `CDSRC_FRONTEND`, `CDSRC`, `CDSRC_STUBS`, `AUTH`, `AUTH_LOGIN_API`, `AUTH_LOGIN_STUB`, `AUTH_DES_STUB`, `CENTRALISED_AUTHORISATION_SERVER`, `BAS_GATEWAY`, `BAS_GATEWAY_FRONTEND`, `CUSTOMS_DATA_STORE`, `CUSTOMS_FINANCIALS_HODS_STUB`, `CUSTOMS_EMAIL_FRONTEND`, `CUSTOMS_EMAIL_PROXY`, `CUSTOMS_EMAIL_STUBS`, `UPLOAD_CUSTOMS_DOCUMENTS_FRONTEND`, `UPSCAN_STUB`, `OBJECT_STORE`, `INTERNAL_AUTH`, `ADDRESS_LOOKUP`, `ADDRESS_LOOKUP_FRONTEND`, `BANK_ACCOUNT_REPUTATION`, `CONTACT_FRONTEND`, `FEEDBACK_FRONTEND`, `ACCESSIBILITY_STATEMENT_FRONTEND`, `ASSETS_FRONTEND_2`, `EMAIL`, `HMRC_EMAIL_RENDERER`, `IDENTITY_VERIFICATION`, `TAX_ENROLMENTS`, `TRACKING_CONSENT_FRONTEND`, `USER_DETAILS`, `KEYSTORE` |
| `CDSRC_TEST`                 | A smaller set of the services needed to test CDS Reimbursements                                                                    | `CUSTOMS_VIEW_AND_AMEND`, `CDSRC_FRONTEND`, `CDSRC`, `CDSRC_STUBS`, `AUTH`, `AUTH_LOGIN_API`, `AUTH_LOGIN_STUB`, `BAS_GATEWAY`, `BAS_GATEWAY_FRONTEND`, `CUSTOMS_DATA_STORE`, `CUSTOMS_FINANCIALS_HODS_STUB`, `UPLOAD_CUSTOMS_DOCUMENTS_FRONTEND`, `UPSCAN_STUB`, `FEEDBACK_FRONTEND`, `IDENTITY_VERIFICATION`, `TRACKING_CONSENT_FRONTEND`, `USER_DETAILS`                                                                                                                                                                                                                                                       |
| `CUSTOMS_VIEW_AND_AMEND_ALL` | This service and the dependencies it needs, without the claim frontend                                                             | See [service-manager-config](https://github.com/hmrc/service-manager-config/blob/main/profiles.json)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `CDSRC_DEP`                  | Only the dependencies of the CDS Reimbursements services, for when you run all of them from source                                | See [service-manager-config](https://github.com/hmrc/service-manager-config/blob/main/profiles.json)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

| Service                             | Port  | Repository                                                                                         |
|-------------------------------------|-------|----------------------------------------------------------------------------------------------------|
| `CUSTOMS_VIEW_AND_AMEND`            | 9399  | This service                                                                                       |
| `CDSRC`                             | 7501  | [cds-reimbursement-claim](https://github.com/hmrc/cds-reimbursement-claim)                         |
| `CDSRC_FRONTEND`                    | 7500  | [cds-reimbursement-claim-frontend](https://github.com/hmrc/cds-reimbursement-claim-frontend)       |
| `CDSRC_STUBS`                       | 7502  | [cds-reimbursement-claim-stubs](https://github.com/hmrc/cds-reimbursement-claim-stubs)             |
| `UPLOAD_CUSTOMS_DOCUMENTS_FRONTEND` | 10110 | [upload-customs-documents-frontend](https://github.com/hmrc/upload-customs-documents-frontend)     |
| `AUTH_LOGIN_STUB`                   | 9949  | [auth-login-stub](https://github.com/hmrc/auth-login-stub)                                         |

## Endpoints

All paths are relative to `/claim-back-import-duty-vat/claims-status`. Unless marked otherwise, they need an [authenticated user with the HMRC-CUS-ORG enrolment](#enrolment-required). A user who is not signed in is redirected to the sign-in page. A user without the enrolment is redirected to `/not-subscribed-for-cds`.

Case numbers look like `NDRC-1234` (overpayments and rejected goods) or `SCTY-1234` / `SEC-1234` (securities).

| Method | Path                                  | Purpose                                                                                       | Sample request (query / form body)                                                                                                                                                         | Response                                                                                                                                                             |
|--------|---------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GET    | `/`                                   | Claims overview (landing page): number of claims in progress, needing more information and closed | –                                                                                                                                                                                          | `200`                                                                                                                                                                |
| POST   | `/`                                   | Search for a claim from the overview page                                                    | `search=NDRC-1234`                                                                                                                                                                         | One match: `303` → `/claim/:claim`<br>Several matches: `200` with results<br>No match: `200` with "not found"<br>Empty: `400`                                        |
| GET    | `/claims-in-progress`                 | Claims in progress                                                                            | `?page=1`                                                                                                                                                                                  | `200`                                                                                                                                                                |
| GET    | `/claims-need-more-info`              | Claims that need more information                                                             | `?page=1`                                                                                                                                                                                  | `200`                                                                                                                                                                |
| GET    | `/claims-closed`                      | Closed claims                                                                                 | `?page=1`                                                                                                                                                                                  | `200`                                                                                                                                                                |
| GET    | `/find-a-claim`                       | Search for a claim                                                                            | –                                                                                                                                                                                          | `200`                                                                                                                                                                |
| POST   | `/find-a-claim`                       | Search for a claim by case number or declaration ID (MRN or entry number)                     | `search=NDRC-1234`                                                                                                                                                                         | Same as `POST /`                                                                                                                                                     |
| GET    | `/claim/:claim`                       | Claim details                                                                                 | `/claim/NDRC-1234`                                                                                                                                                                         | `200`<br>Not connected to the user's EORI, or not found: `200` with "not found"<br>Invalid case number: `404`<br>Back end returns `500`: `303` → `/new-tax-type-code-validation/:claim` |
| GET    | `/new-tax-type-code-validation/:claim`| Error page for claims with an unsupported tax type code                                       | `/new-tax-type-code-validation/NDRC-1234`                                                                                                                                                  | `200`<br>Unknown claim: `303` → `/`                                                                                                                                  |
| GET    | `/choose-file-type/:claim`            | Start a file upload: choose the type of document                                              | `/choose-file-type/NDRC-1234`                                                                                                                                                              | `200`                                                                                                                                                                |
| POST   | `/choose-file-type`                   | Submit the document type                                                                      | `value=commercial-invoice`<br>`value`: `air-waybill`, `bill-of-lading`, `packing-list`, `substitute-entry`, `commercial-invoice`, `import-export-declaration`, `proof-of-authority`, `calculation-worksheet`, `other-supporting-documents` | `303` → `/choose-files`<br>Invalid: `400`                                                                                                                            |
| GET    | `/choose-files`                       | Start an upload journey in upload-customs-documents-frontend                                  | –                                                                                                                                                                                          | `303` → `upload-customs-documents/choose-files`                                                                                                                      |
| POST   | `/upscan-notification`                | Callback from upload-customs-documents-frontend with the uploaded files. *No CSRF check; needs an HMRC-CUS-ORG enrolment, otherwise `403`* | `{"nonce": 12345, "uploadedFiles": [{"upscanReference": "ref-1", "downloadUrl": "https://...", "uploadTimestamp": "2024-01-01T10:00:00Z", "checksum": "...", "fileName": "invoice.pdf", "fileMimeType": "application/pdf", "fileSize": 1024, "description": "Commercial invoice"}], "cargo": {"caseNumber": "NDRC-1234"}}` | `204`<br>Nonce does not match: `401`                                                                                                                                 |
| GET    | `/submit-amendment`                   | Submit the uploaded files to CDFPay (DEC64)                                                   | –                                                                                                                                                                                          | `303` → `/amendment-submitted`                                                                                                                                       |
| GET    | `/amendment-submitted`                | Confirmation page                                                                             | –                                                                                                                                                                                          | `200`<br>Not submitted yet: `303` → `/choose-files`                                                                                                                  |
| GET    | `/verify-your-email`                  | Shown when the user has no verified email address                                             | –                                                                                                                                                                                          | `200`                                                                                                                                                                |
| GET    | `/not-subscribed-for-cds`             | Shown when the user has no CDS subscription. *No authentication needed*                       | –                                                                                                                                                                                          | `200`                                                                                                                                                                |
| GET    | `/not-found`                          | Not found page. *No authentication needed*                                                    | –                                                                                                                                                                                          | `200`                                                                                                                                                                |
| GET    | `/logout-survey`                      | Sign out. *No authentication needed*                                                          | –                                                                                                                                                                                          | `303` → `bas-gateway` sign-out                                                                                                                                       |
| GET    | `/logout`                             | Sign out. *No authentication needed*                                                          | –                                                                                                                                                                                          | `303` → `bas-gateway` sign-out                                                                                                                                       |

## Enrolment Required
Sign in through the auth login stub ([Local](http://localhost:9949/auth-login-stub/gg-sign-in), [QA](https://www.qa.tax.service.gov.uk/auth-login-stub/gg-sign-in), [Staging](https://www.staging.tax.service.gov.uk/auth-login-stub/gg-sign-in)). Enter the details below and select **Submit**.

| Field            | Value                                                                                                                                                         |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Redirect URL     | Local: `http://localhost:9399/claim-back-import-duty-vat/claims-status`<br>QA: `/claim-back-import-duty-vat/claims-status`<br>Staging: `/claim-back-import-duty-vat/claims-status` |
| Enrolment Key    | `HMRC-CUS-ORG`                                                                                                                                                |
| Identifier Name  | `EORINumber`                                                                                                                                                  |
| Identifier Value | A GB EORI number, e.g. `GB744638982000` or `GB744638982001`                                                                                                   |

If the `features.limited-access` flag is on, the EORI must also be in the allow list.

## Developer Notes

### Feature flags
Feature flags are set in [conf/application.conf](conf/application.conf), under the `features` key:

| Flag                         | Default | Description                                                                                                                                               |
|------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `features.include-xi-claims` | `true`  | Also shows claims made under the user's XI EORI                                                                                                           |
| `features.limited-access`    | `false` | Only allows users whose EORI is in the allow list in `limited-access-eori-csv-base64`. The allow list is a comma-separated list of EORIs, Base64 encoded |

### Scalafmt
The code is formatted with [sbt-scalafmt](https://scalameta.org/scalafmt/docs/installation.html#sbt), using the rules in `.scalafmt.conf`.

Check that all project files are formatted as expected:

```bash
sbt scalafmtCheckAll scalafmtSbtCheck
```

Format `*.sbt` and `project/*.scala` files:

```bash
sbt scalafmtSbt
```

Format all project files:

```bash
sbt scalafmtAll
```

## License
This code is open source software licensed under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html).
