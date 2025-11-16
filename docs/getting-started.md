# Getting Started with OSINT Team Links

## Introduction

Welcome to OSINT Team Links - a curated collection of 769 free, web-based Open Source Intelligence (OSINT) tools organized into 57+ categories. This guide will help you navigate and effectively use these resources for your investigations.

## What is OSINT?

**Open Source Intelligence (OSINT)** is the practice of collecting information from publicly available sources. This includes:

- Public records and databases
- Social media platforms
- News articles and publications
- Websites and web archives
- Satellite and aerial imagery
- Government and corporate filings

## Who Should Use This Resource?

This collection is designed for:

- **Security Researchers:** Threat intelligence, vulnerability research, incident response
- **Journalists:** Investigative reporting, fact-checking, source verification
- **Private Investigators:** Background checks, asset discovery, surveillance
- **Law Enforcement:** Criminal investigations, digital forensics, intelligence gathering
- **Business Analysts:** Competitive intelligence, market research, due diligence
- **Academics:** Research, data collection, verification

## Quick Start Guide

### Step 1: Understand the Categories

The main README.md file contains 57+ categories organized by investigation type:

**Core Investigation Categories:**
- People Investigations
- Phone Numbers
- E-mail Search
- Username Check
- Arrests, Inmate & Court Search

**Technical Research:**
- Domain and IP Research
- Devices (IoT)
- Cryptocurrency Tracking
- Code Search

**Geospatial Intelligence:**
- Geospatial Research and Mapping Tools
- Real Estate
- Flight Tracking
- Marine & Cargo Tracking

**Social Media Intelligence:**
- Facebook, Twitter, Instagram, Reddit
- VKontakte, Telegram, Pinterest
- Real-Time Social Media Search

**Digital Forensics:**
- Image Analysis
- Video Search
- Audio Streams
- Document Search

### Step 2: Choose Your Starting Point

**For Person Investigations:**
1. Start with "People Investigations" category
2. Move to "Username Check" for social media
3. Use "E-mail Search" for contact information
4. Check "Phone Numbers" for additional verification

**For Domain/Website Investigations:**
1. Begin with "Domain and IP Research"
2. Check "Web History and cached websites"
3. Use "Similar Sites Search"
4. Explore "Code Search" for technical details

**For Geographic Investigations:**
1. Start with "Geospatial Research and Mapping Tools"
2. Check "Real Estate" for property records
3. Use "Live Webcams & Streams" for real-time views
4. Analyze with "Sun and lunar Tools" for shadow/time verification

### Step 3: Navigate the Main README

The main README.md file is organized with:

```markdown
## Category Name

- [Tool Name](https://tool-url.com) <br>
- [Tool Name 2](https://tool-url-2.com) <br>
```

**Tips for Navigation:**
- Use Ctrl+F (Cmd+F on Mac) to search for specific tools or keywords
- Bookmark frequently used categories
- Links point directly to search features, not homepages
- All tools are free and web-based

## Basic Investigation Workflow

### 1. Define Your Objective

**Examples:**
- "Find contact information for John Smith in California"
- "Verify the authenticity of a profile picture"
- "Research the ownership structure of ABC Corp"
- "Locate the origin of a suspicious email"

### 2. Select Relevant Categories

**Person Investigation:**
```
People Investigations → Username Check → E-mail Search →
Social Media → Phone Numbers → Real Estate
```

**Digital Evidence Verification:**
```
Image Analysis → Image Search → Web History →
Fact Checking → Social Media
```

**Company Research:**
```
Company Research → Domain and IP Research →
Expert Search → Job Search Resources → Social Media
```

### 3. Cross-Reference Results

**Best Practices:**
- Use multiple tools from the same category
- Verify findings across different data sources
- Document your methodology
- Save evidence (screenshots, archived pages)

### 4. Document Your Findings

Create an investigation log:
```
Investigation: [Subject Name/Description]
Date: [Date]
Objective: [What you're trying to find]

Tools Used:
1. [Tool Name] - [URL] - [Findings]
2. [Tool Name] - [URL] - [Findings]

Results:
[Summary of discoveries]

Next Steps:
[Additional research needed]
```

## Essential Tools for Beginners

### Top 10 Tools to Start With

1. **Google Advanced Search** (General Search)
   - Most powerful starting point
   - Use operators: site:, filetype:, intitle:, etc.

2. **Wayback Machine** (Web History)
   - View historical versions of websites
   - Recover deleted content

3. **TinEye / Google Images** (Image Search)
   - Reverse image search
   - Find image sources and variations

4. **WHOIS Lookup** (Domain Research)
   - Domain registration information
   - Historical ownership data

5. **Have I Been Pwned** (E-mail Search)
   - Check if email appeared in data breaches
   - Password exposure verification

6. **Pipl / ThatsThem** (People Search)
   - Comprehensive people search engines
   - Contact information discovery

7. **Shodan** (Devices/IoT)
   - Internet-connected device search
   - Security vulnerability discovery

8. **Flight Radar 24** (Flight Tracking)
   - Real-time aircraft tracking
   - Historical flight data

9. **MarineTraffic** (Marine Tracking)
   - Vessel positions and routes
   - Port activity monitoring

10. **Reddit Search** (Forum Search)
    - Community discussions
    - User history analysis

## Search Techniques

### Google Dorking Basics

**Site-specific searches:**
```
site:linkedin.com "John Smith" "California"
site:facebook.com "example@email.com"
```

**File type searches:**
```
filetype:pdf "confidential"
filetype:xlsx site:example.com
```

**Exact phrase matching:**
```
"exact phrase here"
```

**Exclude terms:**
```
cybersecurity -certification
```

**Combine operators:**
```
site:github.com "API key" filetype:json
```

### Social Media Search Tips

**Username Discovery:**
1. Use "Username Check" tools to find accounts across platforms
2. Try variations (john_smith, johnsmith, john.smith)
3. Check bio/about sections for other usernames

**Profile Analysis:**
1. Check profile creation date
2. Review post history timeline
3. Analyze connections/followers
4. Look for linked accounts

**Content Discovery:**
1. Search hashtags related to person/topic
2. Use platform-specific search operators
3. Check tagged photos/mentions
4. Review comments and interactions

### Image Analysis Workflow

**Step 1: Metadata Extraction**
- Use ExifTool or Metapicz
- Extract GPS coordinates, camera info, timestamps
- Note software used for editing

**Step 2: Reverse Image Search**
- Search with TinEye, Google Images, Yandex
- Find original source and variations
- Check when image first appeared online

**Step 3: Manipulation Detection**
- Use FotoForensics for ELA analysis
- Check for cloning, splicing, manipulation
- Verify shadows and lighting consistency

**Step 4: Geolocation**
- Extract GPS coordinates from EXIF
- Identify landmarks, signs, architecture
- Use Google Earth/Street View for verification
- Cross-reference with sun position/shadows

## Privacy and Legal Considerations

### Ethical Guidelines

**DO:**
- ✅ Respect privacy laws (GDPR, CCPA, etc.)
- ✅ Obtain proper authorization for investigations
- ✅ Use tools within their terms of service
- ✅ Verify information from multiple sources
- ✅ Document your methodology
- ✅ Protect sensitive investigation data

**DON'T:**
- ❌ Access unauthorized systems or accounts
- ❌ Use information for harassment or stalking
- ❌ Violate platform terms of service
- ❌ Doxx individuals publicly
- ❌ Share private information without authorization
- ❌ Use social engineering or deception

### Legal Compliance

**United States:**
- Computer Fraud and Abuse Act (CFAA)
- Electronic Communications Privacy Act (ECPA)
- State privacy laws vary

**European Union:**
- General Data Protection Regulation (GDPR)
- Restrictions on processing personal data
- Right to be forgotten considerations

**International:**
- Research local laws before investigation
- Different jurisdictions have different rules
- Some tools may be restricted in certain countries

### Operational Security (OPSEC)

**Protect Your Identity:**
- Use VPN or Tor when appropriate
- Separate investigation accounts from personal
- Be aware of platform tracking and logging
- Consider using virtual machines

**Minimize Digital Footprint:**
- Some tools notify subjects of lookups
- Social media platforms may show "profile viewers"
- Be aware that your searches leave traces
- Use passive techniques when stealth is required

**Secure Your Data:**
- Encrypt sensitive investigation files
- Use secure password managers
- Enable 2FA on all accounts
- Regularly backup investigation data

## Common Use Cases

### Use Case 1: Background Check

**Objective:** Verify identity and background of potential business partner

**Workflow:**
1. People Investigations → Find basic information
2. Social Media → Verify online presence
3. Company Research → Check business affiliations
4. Court Records → Search for legal issues
5. E-mail/Phone → Verify contact information
6. Real Estate → Check property ownership
7. Web Archives → Review historical online presence

### Use Case 2: Phishing Email Investigation

**Objective:** Determine if suspicious email is malicious

**Workflow:**
1. E-mail Search → Check sender legitimacy
2. Domain Research → WHOIS lookup of sender domain
3. Link Checking → Analyze URLs without clicking
4. Web History → Check domain age and history
5. Fact Checking → Verify claims in email
6. Scam Emails → Check against known scam databases

### Use Case 3: Social Media Profile Verification

**Objective:** Determine if social media profile is authentic or fake

**Workflow:**
1. Image Search → Reverse search profile pictures
2. Username Check → Find other accounts with same username
3. Social Media Tools → Analyze account age, activity patterns
4. E-mail Search → Verify associated email
5. People Search → Cross-reference with public records
6. Fact Checking → Verify biographical claims

### Use Case 4: Company Due Diligence

**Objective:** Research company before business deal

**Workflow:**
1. Company Research → Corporate registries, filings
2. Domain Research → Website age, ownership
3. Expert Search → Verify executive credentials
4. Job Search → Review hiring patterns, employee reviews
5. Social Media → Check company reputation
6. News Search → Find articles, press releases
7. Real Estate → Verify physical locations

## Advanced Techniques

### Temporal Analysis

**Time-based Investigation:**
- Use web archives to track changes over time
- Analyze social media post timestamps
- Correlate events across platforms
- Use sun/shadow analysis for photo verification

### Network Mapping

**Connection Discovery:**
- Map social media connections
- Identify shared contacts
- Analyze company affiliations
- Track domain relationships

### Cross-Platform Correlation

**Multi-Source Verification:**
- Find same username across platforms
- Correlate posting times/patterns
- Match biographical details
- Verify contact information consistency

### Passive Reconnaissance

**Non-Alerting Techniques:**
- Use cached pages instead of live sites
- Employ third-party analytics tools
- Leverage public databases
- Avoid direct account interactions

## Troubleshooting

### Common Issues

**Problem:** Link doesn't work
**Solution:**
- Try web archive for cached version
- Search for alternative tools in same category
- Report dead link to repository maintainers

**Problem:** Tool requires payment
**Solution:**
- Check if free tier is available
- Look for alternative free tools in category
- Report paid tool to maintainers (against guidelines)

**Problem:** No results found
**Solution:**
- Try alternative spelling/formatting
- Use multiple tools from same category
- Expand to related categories
- Verify information is publicly available

**Problem:** Too many results
**Solution:**
- Use advanced search operators
- Add more specific criteria
- Combine with other data points
- Use Boolean operators (AND, OR, NOT)

## Next Steps

### Continue Learning

**Resources:**
- Join Open OSINT Slack community
- Follow OSINT practitioners on Twitter
- Read IntelTechniques.com blog
- Practice with CTF challenges

**Skill Development:**
- Learn Google dorking operators
- Practice image geolocation
- Study social media analytics
- Master domain reconnaissance

**Stay Updated:**
- New OSINT tools emerge regularly
- Follow repository updates
- Join OSINT community discussions
- Attend conferences (OSINT Summit, etc.)

### Contributing

Help improve this resource:

1. **Report Dead Links:** Use "404" in commit message
2. **Suggest New Tools:** Submit pull request
3. **Share Workflows:** Document investigation techniques
4. **Join Community:** Participate in Slack discussions

## Quick Reference Card

### Investigation Cheat Sheet

| Investigation Type | Primary Categories | Essential Tools |
|-------------------|-------------------|-----------------|
| Person | People Investigations, Social Media, E-mail | Pipl, ThatsThem, Username check |
| Company | Company Research, Domain Research | OpenCorporates, WHOIS, SEC EDGAR |
| Image | Image Analysis, Image Search | ExifTool, TinEye, FotoForensics |
| Domain | Domain Research, Web History | WHOIS, Shodan, Wayback Machine |
| Location | Geospatial, Real Estate, Webcams | Google Earth, Property records |
| Social Media | Platform-specific categories | Native search + third-party tools |

### Essential Search Operators

| Operator | Purpose | Example |
|----------|---------|---------|
| `site:` | Search specific site | `site:linkedin.com "John Smith"` |
| `filetype:` | Find specific file types | `filetype:pdf annual report` |
| `intitle:` | Search page titles | `intitle:"index of"` |
| `inurl:` | Search URLs | `inurl:admin` |
| `"exact"` | Exact phrase match | `"john smith california"` |
| `-term` | Exclude term | `jaguar -car` |
| `OR` | Either term | `cat OR dog` |
| `*` | Wildcard | `"john * smith"` |

---

**Need Help?**
- Check the main README.md for full tool list
- Join the Open OSINT Slack community
- Review the command-reference.md for specific techniques
- See workflow-examples.md for detailed case studies

**Ready to start?** Open the main README.md and begin exploring!
