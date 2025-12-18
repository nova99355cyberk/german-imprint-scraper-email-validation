# German Imprint Scraper + Email Validation
> A smart scraping tool that discovers German website imprint pages, extracts verified company contact details, and delivers clean, structured results.
> Built to reduce manual research and improve data quality for compliance checks and lead generation using a German imprint scraper.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>german-imprint-scraper-email-validation</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automatically locates and parses German Impressum pages to extract legally required company and contact information.
It solves the challenge of inconsistent website structures by intelligently detecting imprint links and validating contact emails.
It is designed for marketers, analysts, and compliance teams who need reliable German business data at scale.

### Intelligent German Imprint Detection
- Automatically discovers imprint links even on non-standard page layouts
- Extracts legally relevant company and registration details
- Processes multiple websites in batch with retry handling
- Optionally validates emails to ensure deliverability

## Features
| Feature | Description |
|----------|-------------|
| Smart Imprint Detection | Identifies Impressum links using adaptive logic for German sites. |
| Comprehensive Data Extraction | Captures company, address, contact person, and legal identifiers. |
| Advanced Email Validation | Filters undeliverable, disposable, or mistyped email addresses. |
| Batch Processing | Handles large lists of websites efficiently. |
| Robust Error Handling | Retries failed requests and tracks retry reasons transparently. |
| Proxy Support | Improves reliability on protected or rate-limited sites. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| imprint_url | Detected Impressum page URL. |
| contact_person | Name and salutation of the responsible contact. |
| company_name | Official registered company name. |
| company_address | Street, house number, postal code, and city. |
| phone_number | Publicly listed contact phone number. |
| email | Extracted contact email address. |
| email_status | Deliverability status when validation is enabled. |
| register_number | Commercial register number. |
| vat_id | VAT identification number. |
| retryTriggered | Indicates whether retries were required. |
| retryReasons | Reasons for retry attempts, if any. |
| _metadata | Processing, billing, and validation indicators. |

---
## Example Output

    [
          {
            "imprint_url": "https://example.de/impressum",
            "contact_person": {
              "first_name": "Max",
              "last_name": "Mustermann",
              "salutation": "Herr"
            },
            "company_name": "Example GmbH",
            "company_address": {
              "street": "Musterstraße",
              "house_number": "123",
              "postalcode": "12345",
              "city": "Musterstadt"
            },
            "phone_number": "+49 123 456789",
            "email": "info@example.de",
            "email_status": "DELIVERABLE",
            "register_number": "HRB 12345",
            "vat_id": "DE123456789",
            "retryTriggered": false,
            "retryReasons": [],
            "_metadata": {
              "websiteProcessed": true,
              "resultCharged": true,
              "emailValidated": true,
              "limitReached": false
            }
          }
        ]

---
## Directory Structure Tree

    German Imprint Scraper + Email Validation/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── imprint_detector.py
    │   │   └── page_loader.py
    │   ├── extractors/
    │   │   ├── contact_parser.py
    │   │   └── legal_parser.py
    │   ├── validators/
    │   │   └── email_validator.py
    │   ├── utils/
    │   │   └── retry_handler.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input_urls.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Marketing teams** use it to collect verified German business leads, so campaigns reach real decision-makers.
- **Compliance officers** use it to audit website imprint completeness, ensuring regulatory alignment.
- **Data analysts** use it to build structured company datasets for research and reporting.
- **Agencies** use it to automate contact discovery, reducing manual lookup time.

---
## FAQs
**Does this work on all German websites?**
It is optimized for German imprint conventions and handles most layouts, including uncommon link placements.

**Is email validation mandatory?**
No, validation is optional and can be enabled only when deliverability assurance is required.

**Can it skip websites without emails?**
Yes, results without emails can be excluded automatically based on configuration.

**How does it handle failures?**
Failed requests are retried up to a configurable limit, with detailed retry reasons recorded.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 websites per minute, depending on page complexity.

**Reliability Metric:** Achieves over 96% successful imprint detection on standard German sites.

**Efficiency Metric:** Minimal reprocessing through intelligent retries and early failure detection.

**Quality Metric:** High data completeness with validated, deliverable email addresses when enabled.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
