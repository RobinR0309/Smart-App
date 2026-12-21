# SMART Health Patient App

A patient-facing SMART on FHIR app that helps patients review
their health information in one interactive dashboard. It runs
as static files on GitHub Pages against the SMART Health IT R4
sandbox, which holds **synthetic patients only**.

- **App:** https://robinr0309.github.io/Smart-App/launch.html
- **Repository:** https://github.com/RobinR0309/Smart-App

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://robinr0309.github.io/Smart-App/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). |
| Launch mode | Patient standalone launch |
| Settings to enter | None for the configured sandbox demonstration. |
| Hosting | GitHub Pages |

Steps

1. Open the patient sign-in page.
2. Select a synthetic patient in the SMART Health IT sandbox.
3. Review the requested permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** the SMART Health
   dashboard displays Patient Demographics and clinical summary cards.
5. Expand a card to review its recorded information.
6. Select **See more** when additional history is available.
7. Under **Share your summary**, select **Create link** to generate
   a SMART Health Link and QR code.
8. Select **Sign out** when finished.

`health.html` confirms that the static site is being served.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who want to review their health
information in a consolidated, understandable format.

**Problem:** health information can be spread across separate
clinical records, making it difficult for patients to review
their history in one place.

**What the patient can do**

- Review name, gender, birth date, and age.
- View recent height, blood pressure, HDL, and LDL results.
- Review PHQ-9, GAD-7, and recognized mental health assessments.
- View mental health diagnoses separately from medical conditions.
- Review available medication reconciliation information.
- Explore healthcare visit history.
- Review allergies and recorded allergy details.
- View immunization history and administration dates.
- Explore social history, including tobacco use and employment.
- Expand historical records and select **See more** for longer lists.
- Share an International Patient Summary using a SMART Health Link
  and QR code.

The dashboard uses a responsive card layout with two columns
on larger screens and one column on mobile devices.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox, using synthetic patient data.

| Resource | Used for |
| --- | --- |
| Patient | Patient demographics and identity |
| Observation | Vital signs, laboratory results, mental health assessments, social history |
| Condition | Medical and mental health diagnoses |
| AllergyIntolerance | Allergy history and available reaction details |
| Immunization | Vaccination records |
| Encounter | Visit history |
| Medication | Medication information used in reconciliation |

**Observation codes**

| Measurement | LOINC code |
| --- | --- |
| Height | `8302-2` |
| Blood pressure panel | `85354-9` |
| Systolic pressure | `8480-6` |
| Diastolic pressure | `8462-4` |
| HDL | `2085-9` |
| LDL | `13457-7` |
| PHQ-9 total score | `44261-6` |
| GAD-7 total score | `70274-6` |

The app uses the signed-in patient's record to retrieve
available clinical information.

Resources are organized into dashboard cards. Observation
values include recorded units and dates when available.

Medical conditions and mental health diagnoses are displayed
in separate sections. Mental health assessment history is
limited to recognized assessment scores.

The application reads clinical records without creating,
updating, or deleting them.

## Requirement 3: SMART workflow and settings

| Component | In this app |
| --- | --- |
| Launch type | Patient standalone launch |
| FHIR version | R4 |
| Sandbox | SMART Health IT |
| Starting page | `launch.html` |
| Patient dashboard | `index.html` |
| Client library | `fhirclient.js` 3.0.1 |
| Hosting | GitHub Pages |

**Patient workflow**

    Patient opens launch.html
              |
              v
    SMART Health IT sandbox
              |
              v
    Patient sign-in and approval
              |
              v
    Patient dashboard opens
              |
              v
    Clinical records are displayed
              |
              v
    Patient reviews summary
              |
              v
    Optional SMART Health Link sharing

The application provides a patient-facing workflow using
the SMART Health IT sandbox.

## Requirement 4: Accurate and understandable information

- Results display their recorded units and available dates.
- Recent numeric results display one decimal place.
- Missing values display **Not recorded**.
- Empty sections identify the type of record that was not found.
- Mental health diagnoses and medical conditions appear separately.
- Assessment histories identify the assessment and recorded score.
- Expandable cards provide access to additional information.
- Longer histories include **See more** controls.
- Social history labels omit terminology suffixes such as `(finding)`.
- Loading and error messages are displayed in plain language.

An empty section does not establish that a patient has no
allergies, conditions, or medications.

Clinical values remain unchanged in the source records.
Display formatting is applied in the dashboard.

### Known limitations

- Sandbox patients may have incomplete clinical records.
- Available information varies between synthetic patients.
- Medication reconciliation depends on available records.
- Shared summaries depend on the demonstration service.
- The app is intended for educational demonstration.

## Requirement 5: Responsible development

**Synthetic data:** the demonstration uses the SMART Health IT
R4 sandbox. Real patient information should not be used with
the public demonstration service.

**Educational purpose:** SMART Health demonstrates how a
patient-facing application can present FHIR clinical records.

**Clinical limitations:** the application does not provide
medical diagnoses or treatment recommendations.

**Missing information:** sandbox records may be incomplete.
The dashboard identifies missing values and empty sections.

**Read-only use:** the application displays available clinical
records without modifying them.

**Sharing limitations:** SMART Health Link sharing depends
on a public demonstration service. Use synthetic data only.

## Requirement 6: Kill the Clipboard

SMART Health supports digital sharing of an International
Patient Summary using a SMART Health Link and QR code.

Steps

1. Sign in to SMART Health.
2. Navigate to **Share your summary**.
3. Select **Create link**.
4. View the generated QR code.
5. Open the link in a compatible SMART Health Link viewer.
6. Review the shared patient summary.

The digital summary brings available patient information
together for sharing through a compatible viewer.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient sign-in |
| `index.html` | Displays the patient dashboard and summary |
| `health.html` | Confirms static hosting is available |
| `.nojekyll` | Supports GitHub Pages static publishing |
| `README.md` | Documents the application |

## Diagram

    Patient
       |
       v
    launch.html
       |
       v
    SMART Health IT sandbox
       |
       v
    index.html
       |
       +---- Patient Demographics
       +---- Recent Result History
       +---- Mental Health Assessment History
       +---- Mental Health Diagnoses
       +---- Medication Reconciliation
       +---- Visit History
       +---- Allergies
       +---- Medical Conditions
       +---- Immunizations
       +---- Social History
       |
       v
    Share Your Summary
       |
       v
    SMART Health Link and QR Code

## Testing checklist

- [ ] Patient sign-in opens successfully.
- [ ] Patient Demographics displays the signed-in patient.
- [ ] Recent results display available values and units.
- [ ] Mental health assessment histories expand.
- [ ] Mental health diagnoses appear below assessments.
- [ ] Medication reconciliation displays available records.
- [ ] Visit history displays available encounters.
- [ ] Allergies and immunizations display correctly.
- [ ] Social history expands by category.
- [ ] See more reveals additional records.
- [ ] Empty sections display understandable messages.
- [ ] The dashboard remains usable on mobile.
- [ ] The QR code opens the shared sandbox summary.
- [ ] Sign out returns to the signed-out view.

## Publishing your own copy

1. Fork this repository.
2. Keep the application files at the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**.
5. Choose `main` and `/(root)`.
6. Save the settings.
7. Open your published `launch.html` page.

## References

- [SMART Health IT](https://smarthealthit.org/)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
