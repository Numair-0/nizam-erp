# NIZAM ERP — DIGITAL ADMISSION & MADARSA MANAGEMENT SYSTEM

**Prepared for:** Jamia Arifia, Saiyed Sarawan, Kaushambi (U.P.)\
**Prepared by:** Numair Ahmad Khan
**Version:** 1.0 (System Architecture & Workflow Blueprint)

---

## 1. Executive Summary

Nizam ERP is a complete, bilingual (**Urdu + English**) web portal and management system designed specifically for **Jamia Arifia**. It digitizes the entire student journey—starting from online admission applications on the Jamia website to entrance test hall tickets, merit results, main enrollment, hostel (Darul Iqama), examinations (Imtihaan), Zakat/Chanda accounting, and automated WhatsApp receipts.

---

## 2. Online Admission Portal Workflow (Website to ID Card)

### Phase 1: Public Website & Student Self-Registration

* **Jamia Admission Portal:** Prospective students visit the official website, view available departments (*Sho'ba-jaat* like Hifz, Nazra, Dars-e-Nizami / Aalimiyat), and register using their mobile number (verified via WhatsApp OTP).
* **Online Entrance Test Form (Stage 1):** Students fill in their bilingual details (Urdu & English), Aadhaar, previous madarsa/school, and books studied, and upload their passport photo and signature.
* **Walk-in Desk Support:** For students visiting the campus offline, the Admission Clerk can enter the same form directly from the Admin Panel.

### Phase 2: Automated Hall Ticket & Entrance Examination

* **Instant Hall Ticket Generation:** Upon verification, the system automatically assigns a **Roll Number** and generates the bilingual **Dakhila Test Form & Hall Ticket PDF** with the exam date, timing, and QR verification code—sent directly to the student's dashboard and WhatsApp.
* **Result & Merit List:** Examiners enter test marks in the portal, and the official **Merit List** is published online.

### Phase 3: Main Admission, Zamanat Nama & Final Enrollment

* **Unlocked Stage 2 Form:** Qualified students log into their dashboard to complete remaining statutory details (PEN number, category, height, weight, blood group, complete postal address) and upload Guardian photo & signature.
* **Digital Undertaking (Iqrar-nama & Zamanat Nama):** Students and guardians digitally accept the Jamia rules and *Assumption of Risk (Zamanat Nama)*.
* **Sadr-ul-Mudarriseen (Principal) Approval:** The Principal reviews the digital dossier and clicks **Accept (ہاں)** to generate the permanent **Enrollment Number (اندراج نمبر)**.
* **One-Click Official Printables:** The system instantly generates all 4 official Jamia Arifia documents in pixel-perfect Urdu + English layout:
  1. Dakhila Test Form & Hall Ticket
  2. Main Dakhila Form (with Iqrar-nama)
  3. Zamanat Nama (Assumption of Risk)
  4. Identity Form & Ijazat Nama (with Principal Seal & QR Code)

---

## 3. Complete ERP Modules (Phase-Wise Rollout)

| Phase | Module | Key Capabilities |
| :--- | :--- | :--- |
| **Phase 1** | **Website & Dakhila (Admission)** | Online student portal, Urdu phonetic typing, automated Hall Tickets, Zamanat Nama, Principal approval, QR-verified ID Cards. |
| **Phase 2** | **Hifz / Nazra & Imtihaan** | Daily Para/Sabaq/Manzil tracking for Hifz students; exam scheduling, marksheets, and automated result cards. |
| **Phase 3** | **Darul Iqama (Hostel)** | Room & bed allocation, warden attendance, and student leave/gate-pass tracking. |
| **Phase 4** | **Zakat / Chanda & Payroll** | Separate Shariah-compliant ledgers for Zakat, Sadaqah, and general funds; staff salary & attendance payroll. |
| **Phase 5** | **WhatsApp Automation** | Instant WhatsApp delivery of Hall Tickets, Admission confirmations, fee/donation receipts, and exam notices. |

---

## 4. Security, Roles & Administration

* **Role-Based Access Control (RBAC):** Separate secure logins for **Students**, **Admission Clerks**, **Examiners**, **Hostel Wardens**, **Accountants**, and **Sadr-ul-Mudarriseen (Super Admin)**.
* **Data Privacy & Verification:** Encrypted storage for sensitive IDs (Aadhaar), automated cloud backups, and tamper-proof QR codes on every ID card and receipt.
