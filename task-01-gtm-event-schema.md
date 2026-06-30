# Task 01 - GTM Event Schema

## Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|---|---|---|
| `booking_step_viewed` | Custom dataLayer event fired when each booking step becomes visible | `step_number`, `step_name`, `clinic_location`, `specialty`, `page_location` | Funnel Exploration: booking step visibility and drop-off |
| `booking_step_complete` | Custom dataLayer event fired after successful validation of each step | `step_number`, `step_name`, `clinic_location`, `specialty`, `preferred_date` | Funnel Exploration: completed booking steps |
| `appointment_booking_submitted` | Custom dataLayer event fired after final booking confirmation | `clinic_location`, `specialty`, `preferred_date`, `lead_type`, `page_location` | Key event / Conversion report; Google Ads import audience |
| `call_now_clicked` | GTM click trigger on `tel:` links and call CTA classes | `cta_location`, `clinic_location`, `page_type`, `phone_number` | Engagement report; high-intent call audience |
| `whatsapp_clicked` | GTM click trigger on `wa.me` / WhatsApp widget links | `cta_location`, `clinic_location`, `page_type`, `link_url` | Engagement report; WhatsApp lead audience |
| `patient_guide_form_submitted` | Custom dataLayer event fired after gated guide form validation | `guide_name`, `clinic_location`, `lead_type`, `page_location` | Lead magnet performance; remarketing audience |
| `patient_guide_downloaded` | GTM link click trigger on PDF download URL after form completion | `guide_name`, `file_name`, `file_url`, `page_location` | File download report; content engagement |
| `clinic_location_viewed` | Page view trigger on clinic location page path pattern | `clinic_location`, `city`, `page_type`, `page_location` | Location interest audience; location page report |
| `blog_scroll_depth` | GTM scroll depth trigger at 25%, 50%, 75%, and 90% on blog templates | `article_title`, `article_category`, `scroll_percent`, `page_location` | Blog engagement report; engaged reader audience |
| `specialty_cta_clicked` | GTM click trigger on specialty CTAs | `specialty`, `cta_text`, `cta_location`, `page_type` | Specialty demand analysis; specialty remarketing audience |
| `form_validation_error` | Custom dataLayer event fired when a form step fails validation | `form_name`, `step_number`, `error_field`, `error_type` | UX diagnostics; form abandonment analysis |

## 3-Step Booking Funnel Tracking

GTM cannot reliably infer multi-step form progress by itself. The front-end code should push explicit custom events into `window.dataLayer` when a step is viewed and when a step is successfully completed. GTM then listens for these custom events and forwards them to GA4.

### Step 1 - Location + Specialty Selected

Trigger: custom event `booking_step_complete` after the user selects both clinic location and specialty, and clicks continue.

```json
{
  "event": "booking_step_complete",
  "form_name": "appointment_booking",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "city": "Bengaluru",
  "specialty": "Knee Pain"
}
```

### Step 2 - Contact Details Entered

Trigger: custom event `booking_step_complete` after name, phone, and preferred date pass validation.

```json
{
  "event": "booking_step_complete",
  "form_name": "appointment_booking",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-04",
  "phone_country_code": "+91"
}
```

### Step 3 - Booking Confirmed

Trigger: custom event `appointment_booking_submitted` after the final confirmation succeeds.

```json
{
  "event": "appointment_booking_submitted",
  "form_name": "appointment_booking",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-04",
  "lead_type": "consultation_booking"
}
```

## Surfacing Drop-Off In GA4

In GTM, create GA4 event tags for `booking_step_complete` and `appointment_booking_submitted`, mapping the step and clinic parameters as event parameters. In GA4, mark `appointment_booking_submitted` as a key event.

In GA4 Explore > Funnel Exploration, create a closed funnel:

1. Step 1: `booking_step_complete` where `step_number = 1`
2. Step 2: `booking_step_complete` where `step_number = 2`
3. Step 3: `appointment_booking_submitted`

Break down by `clinic_location`, `city`, `specialty`, and device category. This shows exactly where users abandon the booking journey.

## Google Ads Conversion Import

Import `appointment_booking_submitted` into Google Ads as the primary conversion. It is the strongest business signal because the patient completed the full booking flow, including clinic, specialty, contact details, preferred date, and final confirmation. Clicks on calls or WhatsApp are useful micro-conversions, but they do not confirm that a qualified appointment enquiry was captured.
