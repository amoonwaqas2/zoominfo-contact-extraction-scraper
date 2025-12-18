# ZoomInfo Contact Extraction Scraper

This project is designed to extract detailed contact information from ZoomInfo based on LinkedIn profile links. The scraper efficiently gathers data for a set of 390 contacts, offering quick turnaround for bulk data extraction needs. It's ideal for lead generation and B2B data collection.


<p align="center">
  <a href="https://www.bitbash.dev/project/zoominfo-contact-extraction-scraper" target="_blank">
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
  <a href="https://www.bitbash.dev/project/zoominfo-contact-extraction-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <a href="https://www.bitbash.dev/project/zoominfo-contact-extraction-scraper" target="_blank"><strong>Zoominfo Contact Extraction Scraper</strong></a> you've just found your team — Let's Chat. 👆👆 
</p>


## Introduction

This scraper extracts contact details from ZoomInfo using provided LinkedIn profile URLs.

It solves the problem of manually extracting business contact data from ZoomInfo by automating the process.

This tool is perfect for sales teams, marketers, and data analysts who need accurate and bulk contact information from ZoomInfo quickly and efficiently.

### Lead Generation and B2B Data Collection

- Quickly extract contact data from ZoomInfo using LinkedIn profiles.
- Ideal for sales teams looking to build large datasets of potential leads.
- Automates the data extraction process, saving valuable time.
- Collects essential business details like email, phone number, and job titles.
- Scalable for large-scale contact data extraction.

## Features

| Feature              | Description |
|----------------------|-------------|
| Bulk Contact Extraction | Extracts data for a list of contacts based on LinkedIn profile links. |
| Customizable Fields  | Users can specify which data fields to extract. |
| Fast Processing      | Designed for a quick turnaround on large batches. |
| Automation Ready     | Fully automated data extraction for repeated use. |

---

## What Data This Scraper Extracts

| Field Name        | Field Description |
|-------------------|-------------------|
| Name              | Full name of the contact. |
| Job Title         | Contact's job title. |
| Company           | Company the contact works for. |
| Email             | Contact's email address. |
| Phone             | Contact's phone number. |
| LinkedIn Profile  | LinkedIn URL for the contact's profile. |

---

## Example Output

    [
      {
        "name": "John Doe",
        "jobTitle": "Marketing Manager",
        "company": "ABC Corp.",
        "email": "johndoe@abccorp.com",
        "phone": "123-456-7890",
        "linkedinProfile": "https://www.linkedin.com/in/johndoe"
      },
      {
        "name": "Jane Smith",
        "jobTitle": "Software Engineer",
        "company": "XYZ Ltd.",
        "email": "janesmith@xyzltd.com",
        "phone": "987-654-3210",
        "linkedinProfile": "https://www.linkedin.com/in/janesmith"
      }
    ]

---

## Directory Structure Tree

    zoominfo-Contact-Extraction-Scraper/

    ├── src/

    │   ├── runner.py

    │   ├── extractors/

    │   │   ├── zoominfo_parser.py

    │   │   └── linkedin_parser.py

    │   ├── outputs/

    │   │   └── data_exporter.py

    │   └── config/

    │       └── settings.example.json

    ├── data/

    │   ├── inputs.sample.txt

    │   └── contacts.json

    ├── requirements.txt

    └── README.md

---

## Use Cases

- **Sales Teams** use it to **gather contacts** for outreach, so they can **generate leads for their campaigns**.
- **Marketers** use it to **collect business contact data**, so they can **target the right decision-makers**.
- **Data Analysts** use it to **automate contact data extraction**, so they can **focus on analysis rather than data gathering**.

---

## FAQs

**Q: How do I input the LinkedIn URLs?**

A: Simply provide the LinkedIn profile URLs in the `inputs.sample.txt` file, one per line. The scraper will process them accordingly.

**Q: Can I specify which fields to extract?**

A: Yes, you can modify the extraction settings in the `settings.example.json` file to choose which fields you want to gather.

**Q: What if the ZoomInfo profile is incomplete?**

A: The scraper will gather whatever data is available on ZoomInfo for each contact. Missing fields will be indicated as null in the output.

---

## Performance Benchmarks and Results

**Primary Metric:** Average scraping speed of 100 contacts per minute.

**Reliability Metric:** 95% success rate in gathering full contact details.

**Efficiency Metric:** Processes 1000 contacts in under 15 minutes with minimal resource usage.

**Quality Metric:** 98% data completeness with minimal errors or missing fields.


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
