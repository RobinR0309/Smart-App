# SMART Health Patient App

A patient-facing SMART on FHIR app for reviewing a consolidated health summary. It runs as static files on GitHub Pages with synthetic records from the SMART Health IT R4 sandbox.

- **App** — [Patient sign-in](https://robinr0309.github.io/Smart-App/launch.html)
- **Repository** — [Smart-App](https://github.com/RobinR0309/Smart-App)

## Launch instructions

1. Open [Patient sign-in](https://robinr0309.github.io/Smart-App/launch.html).
2. Select a synthetic patient in the SMART Health IT sandbox and review the requested permissions.
3. After approval, review the patient dashboard.
4. Expand a card to see details. Select **See more** for additional entries where available.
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

The layout uses two columns on larger screens and stacks cards on smaller screens. Mental health diagnoses appear directly below mental health assessment history in the right column.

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

**Recent result codes**

| Measurement | LOINC |
| --- | --- |
| Height | `8302-2` |
| Blood pressure panel | `85354-9` |
| Systolic pressure | `8480-6` |
| Diastolic pressure | `8462-4` |
| HDL | `2085-9` |
| LDL | `13457-7` |
| PHQ-9 total | `44261-6` |
| GAD-7 total | `70274-6` |

The dashboard displays available units and dates. Blood pressure can be read from panel components or separate readings. Clinical resources are displayed without being created, updated, or deleted.

## 3. SMART workflow and settings

| Component | Configuration |
| --- | --- |
| Launch mode | Patient standalone launch |
| FHIR version | R4 |
| Sandbox | SMART Health IT |
| Starting page | `launch.html` |
| Dashboard | `index.html` |
| Client library | `fhirclient.js` 3.0.1 |
| Hosting | GitHub Pages |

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

The SMART Health IT R4 sandbox supplies synthetic test records. The dashboard reads clinical information for the signed-in patient and does not modify clinical resources. The public sharing demonstration is for synthetic data only.

The app presents recorded information for review and does not make diagnoses or recommend treatment. Users should discuss questions about their records with their care team.

**Documentation status** — Claims about secret handling and the contents of a demonstration recording have not been independently verified for this README.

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

## Testing checklist

- [ ] Sign in with a synthetic patient and confirm demographics appear.
- [ ] Check recent results, units, dates, and missing values.
- [ ] Expand mental health assessments and diagnoses.
- [ ] Review medication reconciliation, visits, allergies, and immunizations.
- [ ] Expand social history and use **See more** where available.
- [ ] Check a patient with missing records and confirm other cards still display.
- [ ] Test the layout on a phone-width screen.
- [ ] Create a health link and open its QR code with a compatible viewer.
- [ ] Sign out and confirm the signed-out page appears.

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
