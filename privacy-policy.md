# Privacy Policy for ATM

**Last updated: May 31, 2026**

This Privacy Policy describes how ATM (the "App") collects, uses, and protects your information when you use it on iOS or macOS.

ATM is developed and operated by **Arthur Fedoruk**, an individual developer ("we", "us", "our"). If you have questions, contact **arthur.f@calleague.com**.

---

## 1. Who we are

ATM is a customer relationship and tour-management application for businesses managing clients, partners, marketing, meetings, and team operations.

The App is developed and distributed as a personal project by Arthur Fedoruk. There is no parent company.

---

## 2. What data we collect

ATM collects only the data needed to make the App work. We do **not** sell your data. We do **not** use it for advertising. We do **not** track you across other apps or websites.

### 2.1 Account data
- **Email address** — used for sign-in (handled by Supabase Auth).
- **User ID** — a UUID assigned to you by Supabase when you create an account.

### 2.2 User-generated content
When you use the App, you store the following in your private workspace:
- Names of organizations (clients, partners, agents).
- Names, roles, salaries, and contact details of team members you add.
- Names, phone numbers, emails, and Telegram usernames of contacts and agents you add.
- Meeting titles, dates, notes, and follow-up steps.
- Marketing content (PR articles, email blasts, social posts, events).
- Files you upload (avatars, attachments).
- Financial information you enter (MRR, package prices, payroll, commissions).

All of this is **content you create yourself**. We process it solely to display it back to you and to share it among members of your workspace.

### 2.3 Calendar access (optional)
If you enable Calendar sync in Settings, the App reads and writes calendar events on your device via Apple's EventKit. Events stay on your device and in any account you have connected (e.g., Google Calendar) — we do not send your calendar contents to our servers, except for the meeting records you explicitly create inside ATM.

### 2.4 Photos access (optional)
If you choose to upload an avatar for a client, partner, agent, or team member, the App accesses Photos through the standard iOS PhotosPicker. The image you choose is uploaded to your private workspace storage. We do not access any other photos.

### 2.5 What we do **not** collect
- We do not collect device identifiers (IDFA, advertising IDs).
- We do not use analytics SDKs (no Google Analytics, no Mixpanel, no Facebook SDK).
- We do not track location.
- We do not access your contacts, microphone, or camera.

---

## 3. How we use your data

We use your data **only** for:
- Authenticating you and keeping you signed in.
- Storing, displaying, and editing the records you create.
- Sharing records with other users you explicitly invite to your workspace.
- Sending you local notifications (only if you opt in).

We do not use your data to train AI models, profile you, or sell it to anyone.

---

## 4. Where your data is stored

Your data is stored on **Supabase** (operated by Supabase, Inc., USA), which hosts our database, authentication, and file storage. Supabase's infrastructure is encrypted in transit (HTTPS / TLS) and at rest.

Supabase's privacy policy: https://supabase.com/privacy

Local data (preferences, cached lists) is stored on your device in standard iOS/macOS storage (UserDefaults, application support directory) and is never transmitted to third parties.

---

## 5. Third-party services

ATM uses the following third-party services:

| Service | Purpose | Data sent | Provider |
|---|---|---|---|
| Supabase | Authentication, database, file storage | All workspace data | Supabase, Inc. (USA) |
| Apple EventKit | Calendar sync (optional) | Meeting events (local only) | Apple Inc. |
| Apple PhotosPicker | Avatar upload (optional, future) | Selected images | Apple Inc. |
| YouTrack | Roadmap epic sync (optional, configured by you) | Your YouTrack credentials and queries | JetBrains s.r.o. |

We have no other third-party trackers or SDKs.

---

## 6. Your rights

You have the right to:
- **Access** your data at any time — it is fully visible inside the App.
- **Correct or delete** any record by editing or deleting it directly in the App.
- **Delete your account** — contact arthur.f@calleague.com and we will erase your account and all associated data from Supabase within 30 days. You can also archive or delete individual records yourself.
- **Export** your data — contact us and we will provide a copy of your data in JSON or CSV format.
- **Withdraw consent** — uninstall the App and request account deletion via email.

If you are a resident of the European Union, the United Kingdom, or California, you have additional rights under GDPR / UK GDPR / CCPA, including the right to lodge a complaint with your local data protection authority.

---

## 7. Data retention

We retain your data for as long as your account is active. If you delete your account, all data is permanently erased from Supabase within 30 days. Backups may persist for up to 90 days before being overwritten.

---

## 8. Children's privacy

ATM is not directed at children under 13 (or 16 in the EU). We do not knowingly collect data from children. If you believe a child has created an account, contact us and we will delete it.

---

## 9. International data transfers

ATM is operated from Cyprus / Kazakhstan. Supabase infrastructure is located in the United States. By using the App you consent to the transfer of your data to these jurisdictions.

If you are in the European Union or United Kingdom, the transfer relies on Supabase's Standard Contractual Clauses (SCC) as the legal mechanism.

---

## 10. Security

We use industry-standard practices:
- All network traffic is encrypted via HTTPS / TLS.
- Database access is restricted to authenticated users via Supabase Row Level Security (RLS).
- Files in storage are isolated per workspace.

However, no system is 100 % secure. If we discover a breach affecting your data, we will notify you within 72 hours via the email associated with your account.

---

## 11. Changes to this Policy

If we update this Policy, we will post the new version at this URL and update the "Last updated" date at the top. For material changes, we will also send an in-app notice. Continued use of the App after the change means you accept the new terms.

---

## 12. Contact

For any questions about this Policy or your data, contact:

**Arthur Fedoruk**
Email: **arthur.f@calleague.com**

---

*This Policy is provided in good faith. It is not a legal substitute for advice from a licensed attorney. If your jurisdiction requires additional disclosures (e.g., GDPR Article 13, CCPA §1798.100), feel free to contact us and we will provide the necessary information.*
