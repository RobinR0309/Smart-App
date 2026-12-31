# SMART Health Patient App

A patient-facing SMART on FHIR app for reviewing a consolidated health summary. It runs as static files on GitHub Pages with synthetic records from the SMART Health IT R4 sandbox.

- **App** — https://robinr0309.github.io/Smart-App/launch.html
- **Repository** — https://github.com/RobinR0309/Smart-App

## Launch instructions

1. Open [Patient sign-in](https://robinr0309.github.io/Smart-App/launch.html).
2. Select a synthetic patient in the SMART Health IT sandbox and review the requested permissions.
3. After approval, review the patient dashboard.
4. Expand a card to see details. Select **See more** and **Show less** for additional entries where available.
5. Use **Create link** under **Share your summary** to generate a QR code.
6. Select **Sign out** when finished.

The [health check](https://robinr0309.github.io/Smart-App/health.html) checks whether the static site is served.

## 1. Working app and clear purpose

**Who it is for** — Patients who want to review their health information in one place.

**Problem** — Clinical information is spread across different record types. SMART Health brings the available information into a readable dashboard.

**What the app provides**

- Patient demographics and recent vital signs and laboratory results.
- Mental health assessment history and a separate mental health diagnoses card.
- Medication reconciliation, visit history, allergies, medical conditions, immunizations, and social history.
- Expandable histories and **See more** controls for longer lists.
- A digital summary available through a SMART Health Link and QR code.


## 2. FHIR data retrieval and use

**Data source** — SMART Health IT R4 sandbox, using synthetic patient records.

The app reads records associated with the signed-in patient. In the examples, `{id}` is the patient ID. The count parameter controls the requested page size.

| Resource | Example GET request | Use in the dashboard |
| --- | --- | --- |
| Patient | `Patient/{id}` | Name, gender, birth date, and calculated age |
| Observation | `Observation?patient={id}&_count=100` | Recent results and mental health assessment histories |
| Observation | `Observation?patient={id}&category=social-history&_count=50` | Social history by topic |
| Condition | `Condition?patient={id}&_count=100` | Medical and mental health diagnoses, plus relevant social history |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=100` | Allergy names and available details |
| Immunization | `Immunization?patient={id}&_count=100` | Vaccination history and administration dates |
| Encounter | `Encounter?patient={id}&_count=100` | Visit timeline and available encounter details |
| MedicationRequest | `MedicationRequest?patient={id}&_count=100` | Prescription orders in medication reconciliation |
| MedicationStatement | `MedicationStatement?patient={id}&_count=100` | Reported medication use in medication reconciliation |

The dashboard displays available units and dates. Blood pressure can be read from panel components or separate readings. Clinical resources are displayed without being created, updated, or deleted.

## 3. SMART workflow and settings

Launch type: Standalone, started by the user opening launch.html. The sandbox launch type is 3 (patient standalone), encoded in the launchOptions list. There is no launch context: the app request launch/patient. Patient is selected at sign in.

FHIR server base URL (iss):	sandboxIss is the sandbox issuer build as https://launch.smarthealthit.org/v/r4/sim/ used to authorize and access the FHIR server FHIR.oauth2.authorize then initializes the SMART FHIR process. 

Client ID: my_web_app: identifies the application to the authorization server. The app is a public client with no client secret; PKCE protects the code exchange. The access token only exists in the browser tab’s session storage and is cleared upon sign-out. Temporary credential is issues after sign-in. 

Scopes: openid fhirUser returns an ID token naming the signed-in user. patient/Patient.read patient/Observation.read patient/AllergyIntolerance.read patient/Condition.read patient/Immunization.read patient/Medication.read patient/MedicationRequest.read patient/MedicationStatement.read.read allow reading those resources for any patient who is signed in. All are read-only. 

Redirect URI:	index.html, resolved by the library fhir-client.js to https://robinr0309.github.io/Smart-App/index.html. The authorization server sends the browser here with the authorization code; it must match the app's registered redirect so codes are only delivered to this app.

Starting authorization:	launch.html calls FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss }). The library, fhir-client.js performs discovery, creates the PKCE code_verifier and code_challenge and a state value, saves them in sessionStorage, and redirects the browser to the authorization endpoint.

Completing authorization:	index.html calls FHIR.oauth2.ready(). It checks state, sends the authorization code and code_verifier to the token endpoint, receives the access token, and returns a client. Every client.request() then sends {access token} to the FHIR server.


**Patient workflow**

    Patient opens launch.html
              |
              v
    SMART Health IT sign-in and approval
              |
              v
    Patient dashboard opens in index.html
              |
              v
    Available clinical records appear
              |
              v
    Patient reviews or shares the summary

The SMART client library supports the app's sign-in workflow and provides the client used for patient record requests.

## 4. Accurate and understandable information

- Missing values display **Not recorded**.
- Empty sections identify the type of record that was not returned. An empty section does not establish that a patient has no allergies, conditions, or medications.
- Loading messages appear while records are being requested.
- A failed section displays a plain-language error. Other available sections remain visible.
- Recent numeric results display one decimal place alongside recorded units and available dates. The source values remain unchanged.
- Assessment and result histories expand by item. Longer lists initially show five entries, with **See more** for the rest.
- Social history omits the display suffix `(finding)` while retaining the recorded meaning.

### Known limitations

- Sandbox records can be incomplete and vary between patients.
- Medication reconciliation depends on the records returned by the sandbox.
- The dashboard shows recognized assessment scores and separates medical from mental health diagnoses. Records outside those categories may not appear in those sections.
- Shared summaries depend on the demonstration service.
- This app is an educational demonstration and does not provide medical advice.

## 5. Responsible development

Synthetic Data: The SMART Health IT R4 sandbox supplies synthetic test records. The dashboard reads clinical information for the signed-in patient and does not modify clinical resources. The public sharing demonstration is for synthetic data only.

Limitations: The app presents recorded information for review and does not make diagnoses or recommend treatment. Users should discuss questions about their records with their care team.

Secret Protection: Passwords, tokens, or client secrets are not kept in the repository. The app is a public client with no secrets. The access token is nonexistent outside of the browser tab, which is managed by the library, fhirclient.js. The library is never listed in the repository, and it is cleared by the sign out option. The demo recording does not show token values.

## 6. Kill the Clipboard

The **Share your summary** card lets a patient create an International Patient Summary and share it using a SMART Health Link and QR code.

1. Sign in and open the patient dashboard.
2. Select **Create link** in **Share your summary**.
3. Open the generated link or scan the QR code with a compatible viewer.
4. Review the shared sandbox summary.

The digital summary can reduce repeated entry of the same health information when a patient shares it with another person. The demonstration relies on a public SHL service and is intended for synthetic data.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient sign-in |
| `index.html` | Displays the dashboard and sharing feature |
| `health.html` | Checks static hosting |
| `.nojekyll` | Supports GitHub Pages publishing |
| `README.md` | Documents the project |

## Publishing your own copy

1. Fork the repository.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, then `main` and `/(root)`.
4. Save and open the published `launch.html` page.

## References

- [SMART Health IT](https://smarthealthit.org/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
