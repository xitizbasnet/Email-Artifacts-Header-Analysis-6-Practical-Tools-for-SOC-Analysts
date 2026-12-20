# 📧 Email Artifacts & Header Analysis: 6 Practical Tools for SOC Analysts

A hands-on reference for investigating suspicious email headers, sender spoofing, authentication failures, and mail delivery problems. This guide covers the **six bookmarks** in my Email Artifacts / Header Analysis collection, with descriptions, fictional workplace scenarios, step-by-step investigation methods, and important limitations.

**Audience:** SOC analysts, IT Help Desk teams, Microsoft 365 and Google Workspace administrators, incident responders, and cybersecurity learners.

> **Privacy:** Raw headers can contain employee addresses, internal hostnames, IP addresses, message identifiers, and other sensitive information. Use organization-approved tools, redact sensitive data when appropriate, and do not paste confidential messages into public AI or web services without permission. All scenarios and `.example` domains below are fictional.

## 📖 What can email headers reveal?

- **From:** The displayed author address; it can be spoofed.
- **Reply-To:** Where replies are directed; unexpected differences warrant review.
- **Return-Path:** Envelope bounce address, which may legitimately differ from From.
- **Received:** Mail-server handoffs, usually read from bottom to top, but untrusted earlier entries can be forged.
- **Authentication-Results:** Results recorded by a receiving mail system, such as SPF, DKIM, DMARC, and sometimes Microsoft-specific filtering information.
- **Message-ID:** A message identifier useful for correlation, but not proof of authenticity.
- **Date and timestamps:** Useful for delivery-delay analysis; server clocks and time zones can complicate interpretation.

**Important:** SPF validates an authorized sending path, DKIM validates a cryptographic signature, and DMARC checks alignment with the visible From domain. Even `spf=pass`, `dkim=pass`, and `dmarc=pass` do **not** guarantee that an email is safe. A malicious sender can authenticate a domain they control.

---

## 1. ✨ Gemini

**Official website:** https://gemini.google.com/

**Description:** Google's Gemini is a general-purpose AI assistant, **not a dedicated email-header verification engine**. With approved, sanitized input, it can explain unfamiliar header fields, summarize a complex delivery path, and help an analyst create a structured investigation checklist. It cannot independently validate a pasted header's authenticity or replace trusted mail-gateway evidence.

### Real-world-style scenario: Explaining a suspicious invoice email

An employee forwards a suspicious invoice message. The Help Desk technician understands the sender mismatch but needs a plain-language explanation for the incident ticket.

**Investigation steps:**
1. Export the original headers from the recipient's mailbox.
2. Review authentication results in the organization's trusted mail security console.
3. Remove sensitive addresses, tokens, internal infrastructure, and confidential content from any example shared with an approved AI tool.
4. Ask Gemini to explain the meaning of `From`, `Reply-To`, `Return-Path`, and `Authentication-Results` without making a final verdict.
5. Independently verify every technical conclusion before adding it to the incident record.

**Example finding:** Gemini helps explain why a Reply-To domain differing from the displayed sender is worth investigating. The analyst then confirms the mismatch in the original message and mail logs.

**Best for:** Learning, interpretation, and drafting analyst notes with approved sanitized data.

**Sample prompt:** “Explain these *fictional* email headers to a junior SOC analyst. Identify fields that warrant verification, distinguish facts from assumptions, and do not conclude that the email is malicious solely from header text.”

---

## 2. 🟠 Email Header Analyzer, RFC822 Parser (MXToolbox)

**Official website:** https://mxtoolbox.com/EmailHeaders.aspx

**Description:** MXToolbox parses raw email headers into a readable report, including delivery hops, possible delays, and available SPF/DKIM/DMARC results. The bookmark's wording matches its Email Header Analyzer / RFC822 Parser tool.

### Real-world-style scenario: CEO impersonation attempt

An employee receives an urgent message apparently from the CEO asking for gift cards. The visible display name looks legitimate, but the actual address is unfamiliar.

**Investigation steps:**
1. Obtain the full headers from the recipient's copy of the message.
2. Paste them into MXToolbox only if the data-sharing policy permits.
3. Compare the visible From domain with Reply-To, Return-Path, and authenticated domains.
4. Review the Received chain and authentication verdicts, giving priority to trusted gateway-added headers.
5. Correlate with mail trace and employee reports before classifying the message.

**Example finding:** The display name claims to be the CEO, while the sender and Reply-To domains are unrelated to the company. The team escalates the suspected impersonation and searches for additional recipients.

**Best for:** Readable header parsing, authentication review, and delivery troubleshooting.

---

## 3. 📨 mailheader

**Bookmark note:** The screenshot shows **“mailheader”**, but not its URL or provider. Multiple tools and projects use similar names. **The original service cannot be uniquely verified from the image.**

**Description:** This entry represents a generic email-header inspection or parsing utility until the original bookmark destination is confirmed. Typical capabilities may include displaying message routing, header fields, timestamps, and authentication results; verify the actual service before claiming those features.

### Real-world-style scenario: Investigating a suspicious Reply-To address

A customer service employee receives a message appearing to come from a trusted supplier, but replies are directed to a different domain.

**Investigation steps:**
1. Preserve the original email and extract the complete header.
2. Confirm the exact bookmarked mailheader tool and its privacy policy.
3. Use an approved parser to compare From, Reply-To, Return-Path, and Message-ID.
4. Check the supplier's verified contact details through an existing trusted channel.
5. Record whether the discrepancy has a legitimate business explanation.

**Example finding:** The supplier confirms that the alternate Reply-To address is not authorized, and the team treats the message as suspected business email compromise.

**Best for:** Header-field inspection after confirming the specific product.

---

## 4. 🔠 Messageheader (Google Admin Toolbox)

**Official website:** https://toolbox.googleapps.com/apps/messageheader/

**Description:** Google Admin Toolbox Messageheader analyzes SMTP message headers to help identify delivery delays and approximate points of delay. It is particularly useful for troubleshooting mail routing; it does not, by itself, prove phishing or spoofing. [Official Google Admin Toolbox](https://toolbox.googleapps.com/apps/main/).

### Real-world-style scenario: Delayed verification email

Employees report that one-time passcode emails from a legitimate service arrive 15–20 minutes late, causing the codes to expire.

**Investigation steps:**
1. Collect the complete headers from a delayed email received by an affected user.
2. Submit the headers to Google Messageheader if approved.
3. Review the server hops and timestamps to locate a likely delay.
4. Compare findings with mail gateway queues, message trace, and service-provider status.
5. Escalate to the responsible mail administrator or vendor with the evidence.

**Example finding:** The delivery path suggests that a message spent most of its time queued at an intermediate relay. The administrator checks the relevant queue logs before assigning a root cause.

**Best for:** SMTP routing and email delivery-delay troubleshooting.

---

## 5. 🪟 Message Header Analyzer (Microsoft)

**Official source:** https://github.com/microsoft/MHA/

**Standalone interface:** https://mha.azurewebsites.net/pages/mha.html

**Description:** Microsoft's Message Header Analyzer (MHA) is an Outlook add-in and standalone interface that presents transport headers in a human-readable form. It can help analysts examine routing and message metadata. The Outlook add-in has mailbox permission and deployment considerations, so installation should follow administrator policy.

### Real-world-style scenario: Microsoft 365 phishing alert

A Microsoft 365 user reports an email pretending to be an internal password-reset notice.

**Investigation steps:**
1. Retrieve the original headers from the recipient's message in Outlook or through an approved administrative workflow.
2. Analyze them with Microsoft MHA.
3. Inspect From, Reply-To, Return-Path, Received, and Authentication-Results.
4. Correlate with Exchange Online message trace and Microsoft Defender for Office 365 detections, where licensed and available.
5. Search for additional recipients and investigate suspicious clicks or sign-ins if evidence warrants it.

**Example finding:** The email uses a misleading display name and a sender domain unrelated to the organization's identity system. The analyst documents the suspicious indicators and verifies the delivery record.

**Best for:** Microsoft 365 and Outlook header investigations, routing, and mail-flow troubleshooting.

---

## 6. 🅶 E-Mail Header Analyzer

**Bookmark note:** The screenshot contains the generic title **“E-Mail Header Analyzer”** with no readable provider or URL. The exact bookmarked product is **not confirmed**.

**Representative alternative:** https://mxtoolbox.com/EmailHeaders.aspx

**Description:** Generic header analyzers translate raw SMTP headers into readable routing and authentication information. This representative link is provided for convenience, **not as an assertion that it is the original bookmark**.

### Real-world-style scenario: Why is a legitimate newsletter going to spam?

The marketing team reports that a legitimate newsletter sent through a third-party email platform is landing in recipients' spam folders.

**Investigation steps:**
1. Obtain headers from an actual recipient's copy of the newsletter.
2. Review trusted Authentication-Results for SPF, DKIM, and DMARC.
3. Compare authenticated domains with the visible From domain and examine alignment.
4. Check the email platform's authorized DNS configuration and Exchange Online or other gateway logs.
5. Correct verified configuration issues and retest with a new message.

**Example finding:** DKIM passes for the email provider's domain, but neither DKIM nor SPF aligns with the visible From domain, resulting in a recorded DMARC failure. The team configures authenticated sending for its own domain and retests.

**Best for:** General email authentication and deliverability diagnostics.

---

# 🚀 End-to-end SOC workflow: Suspicious Microsoft 365 password-reset email

**Fictional report:** An employee receives an email titled **“Action Required: Verify Your Microsoft 365 Account”** with a link to `hxxps://m365-security-check[.]example/login`. The domain is fictional and defanged.

### Step 1: Preserve the original evidence

- Save the message or an approved `.eml` export and complete headers.
- Record the recipient, receipt time, subject, sender, and message identifiers.
- Do not click the link or forward the suspicious message to colleagues.

### Step 2: Parse and understand the headers

- Use **Microsoft Message Header Analyzer** or **MXToolbox** if approved.
- Compare From, Reply-To, Return-Path, Message-ID, and trusted Received entries.
- Check authentication results recorded by your own receiving mail system.

### Step 3: Validate authentication and sender identity

- Review SPF, DKIM, and DMARC outcomes and alignment.
- Remember that an authenticated attacker-owned domain can still send phishing.
- Confirm whether the purported sender is an authorized organization or service.

### Step 4: Investigate mail flow and delivery

- Use **Google Messageheader** or **Microsoft MHA** to inspect hops and timing.
- Compare findings with **Exchange Online message trace** or the relevant mail platform's logs.
- Treat earlier Received lines outside the trusted mail boundary cautiously.

### Step 5: Correlate the suspected phishing attempt

- Search for similar emails, recipients, links, and reported clicks.
- Review Microsoft Defender for Office 365 and Entra sign-in alerts if available.
- Determine whether any user entered credentials or approved an unexpected MFA prompt.

### Step 6: Respond and document

- If confirmed malicious, follow approved quarantine, block, and account protection procedures.
- Revoke sessions or reset credentials for affected accounts when warranted.
- Record evidence, confidence, actions, owners, and follow-up tasks.

## 🧾 Example incident record

| Field | Illustrative entry |
|---|---|
| Incident type | Suspected credential phishing |
| Detection source | Employee report to IT Help Desk |
| Subject | Action Required: Verify Your Microsoft 365 Account |
| URL | `hxxps://m365-security-check[.]example/login` (fictional) |
| Tools | Microsoft MHA, MXToolbox, Google Messageheader |
| Key checks | From, Reply-To, Return-Path, SPF, DKIM, DMARC, Received |
| Evidence | Original email, headers, message trace, sign-in logs |
| Assessment | Suspicious; pending evidence correlation |
| Next action | Search for recipients and check account activity |

## 🧭 Which tool should you use?

| Investigation need | Recommended resource |
|---|---|
| Explain header concepts or draft a sanitized incident summary | Gemini, with human verification |
| Parse raw headers and authentication results | MXToolbox |
| Analyze Google Workspace delivery delays | Google Admin Toolbox Messageheader |
| Investigate Microsoft 365/Outlook headers | Microsoft Message Header Analyzer |
| Use a generic header parser | Confirm the specific mailheader / E-Mail Header Analyzer bookmark |

## ⚠️ Important investigation principles

1. **Trust your receiving gateway first:** A sender can forge portions of a message's earlier headers.
2. **SPF/DKIM/DMARC are not phishing verdicts:** Authentication checks identity and alignment, not intent.
3. **Different addresses can be legitimate:** From, Reply-To, and Return-Path differences require context.
4. **Protect data:** Raw headers can reveal sensitive routing and user information.
5. **Do not rely on AI for final classification:** Validate generated interpretations against the original headers and trusted logs.
6. **Preserve evidence:** Keep the original message, timestamps, and message trace identifiers.
7. **Use a layered workflow:** Header analysis, URL reputation, attachment analysis, and user/account telemetry answer different questions.

## 📚 References

- [Google Gemini](https://gemini.google.com/)
- [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx)
- [Google Admin Toolbox Messageheader](https://toolbox.googleapps.com/apps/messageheader/)
- [Microsoft Message Header Analyzer source](https://github.com/microsoft/MHA/)
- [Microsoft documentation on message headers](https://learn.microsoft.com/en-us/connectivity-analyzer/message-header-analyzer)
- [Microsoft MHA standalone interface](https://mha.azurewebsites.net/pages/mha.html)

## 🤝 Contributions

Contributions are welcome. Suggest verified links for the ambiguous bookmarks, correct outdated features, or add sanitized defensive scenarios. Never submit confidential email content, personal information, credentials, or live malicious URLs.

## ⚖️ Disclaimer

For educational and authorized defensive cybersecurity use only. All trademarks belong to their respective owners. Product features and access requirements may change. **The original providers behind “mailheader” and “E-Mail Header Analyzer” could not be confirmed from the screenshot.** All investigation scenarios are fictional.

## 👨‍💻 Maintainer

**Xitiz Basnet**  
IT Help Desk | Cybersecurity Enthusiast  
Kathmandu, Nepal

**Focus:** SOC Operations · Email Header Analysis · Phishing Investigation · Microsoft 365 Security · Incident Response

---

⭐ If this guide is useful, consider starring the repository and sharing it with other cybersecurity learners.
