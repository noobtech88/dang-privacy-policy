# Privacy Policy for Dang Cafe POS

**Effective Date:** December 25, 2026

**Last Updated:** December 25, 2026

## 1. Introduction

Dang Cafe POS ("the App") is a point-of-sale (POS) application designed for Philippine café and restaurant owners to manage counter sales, menu items, payments, and daily reporting. This Privacy Policy explains how the App collects, uses, shares, and protects your information.

We are committed to protecting your privacy and ensuring transparency about our data practices. Please read this policy carefully. If you have any questions, contact us at the address provided in Section 11.

## 2. Data We Collect

### 2.1 Information You Provide
- **Owner and Cashier Credentials:** PIN codes (hashed and stored locally on your device)
- **Café Profile:** Café name, branch name, operating hours, TIN (Tax Identification Number), if provided
- **Cashier Information:** Cashier names and PIN codes (for multi-user access)
- **Menu Data:** Item names, descriptions, prices, categories, sold-out status, and item options (size, sugar, add-ons)
- **Sales Records:** Items sold, quantities, payment method (cash, GCash, bank transfer), reference numbers for GCash and bank transfers, cash amounts, and change
- **Receipt Data:** Customer receipt information derived from sales
- **End-of-Day Reports:** Cash count totals, opening floats, and payment summaries

### 2.2 Automatically Collected Information
- **Device Information:** Android device model, OS version, and app version
- **Network Status:** Whether your device is online or offline
- **Advertising ID:** Your Android Advertising ID (used only for targeted advertising via Google AdMob)
- **Crash Reports and Performance Data:** Anonymized app performance metrics and error logs (if you opt into Google Play Services diagnostics)

### 2.3 Information NOT Collected
- Personal customer information (names, phone numbers, addresses)
- Payment card or financial account details (we accept cash, GCash references, and bank transfer references only—we do not process actual payments)
- Location data or GPS coordinates
- Photos, videos, or audio recordings
- Contact list or calendar data

## 3. How We Use Your Information

### 3.1 Core App Functionality
- **Sales Management:** Processing and storing counter sales, calculating totals, and managing inventory (sold-out flags)
- **Receipt Generation:** Creating and printing receipts for each transaction
- **Multi-User Access:** Authenticating owner and cashier sessions via PIN codes
- **Data Synchronization:** Syncing sales data when your device reconnects to the internet

### 3.2 Analytics and Improvement
- **App Performance:** Analyzing crash reports and usage patterns to improve stability and performance
- **Feature Development:** Understanding which features are used most to prioritize updates and improvements

### 3.3 Advertising
- **Personalized Ads:** Using your Android Advertising ID with Google AdMob to deliver relevant targeted advertisements within the App

### 3.4 Legal Compliance
- **Legal Obligations:** Responding to lawful requests from government authorities, law enforcement, or courts
- **Policy Enforcement:** Investigating and preventing fraud, abuse, or violations of this policy

## 4. Data Storage and Security

### 4.1 Local Storage
- **On-Device Storage:** All sales data, menu data, and credentials are stored locally on your Android device using a local Room database
- **PIN Hashing:** Owner and cashier PIN codes are hashed using bcrypt and are never stored in plain text
- **Device Encryption:** We recommend that you enable full-disk encryption on your Android device for added protection

### 4.2 Cloud Synchronization
- **Firebase/Cloud Sync (if enabled):** When your device is online, sales data is synced to Firebase or our backend server for backup and reporting. This cloud storage is encrypted in transit (TLS/HTTPS)
- **Data Retention:** Synced data is retained for as long as your account is active and for 90 days after account deletion for backup and legal compliance purposes

### 4.3 Security Measures
- **TLS/HTTPS Encryption:** All data transmitted between the App and our servers uses TLS 1.2 or higher
- **Authentication:** Only authenticated users (owner and authorized cashiers) can access the App on a device
- **Third-Party Security:** Our hosting and payment processing partners maintain SOC 2 compliance or equivalent certifications
- **Penetration Testing:** We conduct regular security audits and penetration testing (at least annually)

### 4.4 Data Breach Notification
In the event of a confirmed data breach affecting your personal information, we will notify you via email or in-app notification within 72 hours and provide guidance on protective steps.

## 5. Data Sharing and Disclosure

### 5.1 We Do NOT Sell Your Data
We do not sell, trade, or lease your personal information to third parties for their marketing purposes.

### 5.2 Third-Party Service Providers
We share data with the following service providers on a need-to-know basis:
- **Google AdMob:** Your Android Advertising ID is shared to deliver targeted ads (see Section 3.3)
- **Google Firebase:** Sales and menu data may be synced to Firebase for cloud backup and analytics
- **Hosting Providers:** AWS, Google Cloud, or similar providers that host our backend servers (bound by data processing agreements)

### 5.3 Legal and Regulatory Disclosure
We may disclose your information if required by law, court order, or government request (including from the Bureau of Internal Revenue or Philippine Bureau of Customs).

### 5.4 Business Transfers
If Dang Cafe POS or its parent company undergoes a merger, acquisition, or change of control, your information may be transferred as part of that transaction. We will notify you of any material change to this Privacy Policy resulting from such a transfer.

## 6. Your Rights and Choices

### 6.1 Data Access and Portability
- You have the right to request a copy of all personal data we hold about you
- You can export your menu, sales, and café profile data from the App at any time

### 6.2 Data Correction and Deletion
- You can edit your café profile, menu items, and cashier information within the App
- You can request full deletion of your account and associated data by contacting us (Section 11)
- Upon deletion, we retain data for 90 days for backup and legal compliance, then permanently remove it

### 6.3 Advertising Preferences
- You can reset or manage your Android Advertising ID in your device Settings > Google > Manage your Google Account > Data & privacy
- You can opt out of personalized ads by selecting "Opt out of Ads Personalization" in your device's Google Settings

### 6.4 Opt-Out of Analytics
- You can disable Google Play Services crash reporting in your App Settings or device Settings

## 7. Children's Privacy

Dang Cafe POS is designed for use by café and restaurant owners and staff (minimum age 16+). We do not knowingly collect personal information from children under 13. If we become aware that we have collected data from a child under 13, we will delete it immediately and notify you.

## 8. Cookies and Tracking Technologies

The App does not use cookies. However:
- **Google AdMob** may use advertising identifiers and pixels to track ad performance and serve personalized ads
- **Google Analytics** (if enabled) collects anonymized usage data

You can disable advertising tracking through your Android device settings.

## 9. Data Retention

| Data Type | Retention Period |
|-----------|-----------------|
| Sales Records | Until deletion requested (minimum 7 years recommended for tax purposes) |
| Menu Items | Until deletion requested |
| Café Profile | Until deletion requested |
| Cloud Backups | 90 days after account deletion |
| Crash Reports | 30 days |
| Analytics Data | 26 months |
| Advertising Data | 90 days |

**Note:** Philippine Bureau of Internal Revenue (BIR) recommends retaining sales records for at least 5 years for audit purposes. We recommend you maintain local backups of your sales data.

## 10. International Data Transfers

Your data may be stored on servers located in the United States (AWS, Google Cloud) or other jurisdictions outside the Philippines. By using Dang Cafe POS, you consent to the transfer of your information to countries outside the Philippines. We ensure that such transfers are protected by appropriate safeguards (e.g., standard contractual clauses, adequacy decisions) and comply with applicable laws.

## 11. Contact Us

If you have questions about this Privacy Policy, wish to exercise your rights, or need to report a data breach, contact us at:

**Email:** support@dangcafe.ph (or your company email)
**Mailing Address:**
Dang Cafe POS Support
[Your Company Address]
[City, Country]

**Data Protection Officer:** [Name and email, if applicable]

We will respond to your request within 15 business days.

## 12. Policy Updates

We may update this Privacy Policy from time to time to reflect changes in our practices, technology, legal requirements, or other factors. We will notify you of material changes by:
- Posting the updated policy in the App
- Sending you an email notification
- Requiring your consent before the changes take effect

Your continued use of Dang Cafe POS after updates constitutes your acceptance of the revised Privacy Policy.

## 13. Compliance

Dang Cafe POS complies with:
- **Data Privacy Act of 2012 (RA 10173):** Philippines' primary data protection law
- **Google Play Developer Policy:** App Store privacy and security requirements
- **Android Privacy Standards:** Best practices for secure data handling on Android devices

---

**Version 1.0** | Dang Cafe POS | December 25, 2026
