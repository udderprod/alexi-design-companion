# ALEXI Design Companion

A working prototype of an AI course design companion for academics in the Faculty of Commerce, Law and Management (CLM) at the University of the Witwatersrand. It was built by the ALEXI unit in the CLM Teaching and Learning Centre.

The Companion helps academics prepare their course designs and points them to ALEXI's academic developers at the moments where a person adds the most. It does not replace ALEXI's consultations.

## What is in the prototype

**For academics**
- **Companion:** a chat guide through six colour-coded design stages, which can be worked on in any order: context and learners, learning outcomes, assessment, learning activities, inclusive and accessible design, and building on Ulwazi.
- **Course profile:** school, division or unit, delivery mode, and course name or code.
- **Voice input:** a Speak button for asking questions aloud.
- **File upload:** Word, PDF and Excel files. The file is not kept; only a short, anonymised text extract is saved.
- **Consultation brief:** a one-page summary of the session to bring to a meeting.
- **Referral cards:** at checkpoints, for cases that need a person, or when an academic seems stuck.
- **Workshops:** individual consultation requests, plus requests for workshops, webinars and retreats, with recommendations ranked by school.
- **Resources:** the CLM Course Design Retreat Hub on Ulwazi in four themes, plus files ALEXI adds.
- **How to use:** a guide that opens the first time.

**For ALEXI admins**
- **Insights:** usage by school and for the whole faculty, stage activity, struggle hotspots, workshop demand, requests and the document repository.
- **Data & M365:** exports and setup steps for SharePoint lists, Power Automate and a Power BI dashboard.
- **Build map:** each prototype feature mapped to its Microsoft Copilot Studio equivalent.

## Running it

`index.html` is a single self-contained page.

- **Full version (recommended for testing):** the live prototype runs as a Claude artifact. That version is the only one with live AI answers, saved sessions and requests, the admin view, file uploads to the repository, and voice input.
- **Local or GitHub Pages copy:** open `index.html` in a browser, or turn on GitHub Pages for this repository. This copy runs in **demo mode** only:
  - The chat uses scripted replies.
  - Insights shows illustrative sample data.
  - Nothing is saved.
  - Voice input is hidden.
  - The admin tabs don't appear.

  It is useful for reviewing the layout and flow.

## Status and next steps

This is a prototype for agreeing behaviour before the production build in Microsoft Copilot Studio. The Build map tab lists what ALEXI still needs to supply and the questions the team should settle.

## Data and privacy

- Sessions are stored as anonymised patterns: school, design stage, question topics and referrals.
- Consultation and workshop requests carry the requester's name.
- Uploaded files are reduced to anonymised text extracts.
- In the production build, all data should stay in the Wits Microsoft 365 tenant, with access limited to the ALEXI group. It should also have POPIA sign-off.

## Contacts

General enquiries: COLTStaffSupport@wits.ac.za
