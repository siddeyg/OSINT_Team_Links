# OSINT Workflow Examples

## Real-World Investigation Scenarios

This document provides detailed, step-by-step workflows for common OSINT investigations using the tools from this repository.

---

## Example 1: Comprehensive Person Investigation

**Scenario:** You need to conduct a background investigation on "John Smith" who claims to live in California and work in cybersecurity.

### Phase 1: Initial Discovery

**Step 1: Basic People Search**
- Category: `People Investigations`
- Tools: Pipl, ThatsThem, PeekYou, Spokeo
- Search: "John Smith" + "California" + "cybersecurity"
- Record: Potential matches, addresses, ages, relatives

**Step 2: Social Media Username Discovery**
- Category: `Username Check`
- Tools: Knowem, NameChk, Namecheckr
- Search: Common username patterns (johnsmith, john_smith, jsmith)
- Record: Active accounts across platforms

**Step 3: Email Discovery**
- Category: `E-mail Search`
- Tools: Hunter.io (if company known), Email format patterns
- Search: john.smith@company.com patterns
- Verify: EmailHippo, Verify-email.org
- Check breaches: Have I Been Pwned

### Phase 2: Social Media Analysis

**Step 4: LinkedIn Professional Profile**
- Category: `Major Social Networks` / `Job Search Resources`
- Platform: LinkedIn
- Gather: Employment history, connections, skills, recommendations
- Verify: Cross-reference with company research

**Step 5: Twitter Investigation**
- Category: `Twitter`
- Tools: Twitter Advanced Search, Social Bearing
- Analyze: Tweet history, followers, following, engagement patterns
- Timeline: When account created, posting frequency
- Record: Connections, interests, locations mentioned

**Step 6: Facebook Research**
- Category: `Facebook`
- Tools: Facebook search, Graph Search alternatives
- Gather: Friends network, likes, groups, events
- Location: Check-ins, tagged photos
- Record: Family members, associates

**Step 7: Instagram Analysis**
- Category: `Instagram`
- Analyze: Photos, locations, hashtags, followers
- Download: Key images for reverse search
- Timeline: Posting patterns, travel history

### Phase 3: Digital Footprint Analysis

**Step 8: Image Reverse Search**
- Category: `Image Search`
- Tools: TinEye, Google Images, Yandex
- Search: Profile pictures from social media
- Find: Other accounts, original sources, variations
- Verify: Person is who they claim to be

**Step 9: Image Metadata Analysis**
- Category: `Image Analysis`
- Tools: ExifTool, Metapicz
- Extract: GPS coordinates, camera model, timestamps
- Analyze: Photo authenticity, editing software used
- Map: Locations from GPS data

**Step 10: Username Cross-Reference**
- Category: `Username Check` + Multiple Social Media
- Search: All discovered usernames across platforms
- Find: Additional accounts (Reddit, GitHub, forums)
- Map: Complete digital footprint

### Phase 4: Verification and Background

**Step 11: Address Verification**
- Category: `Real Estate`
- Tools: Zillow, County Assessor databases
- Verify: Claimed addresses, property ownership
- Find: Previous addresses, neighbors
- Record: Property values, ownership history

**Step 12: Phone Number Verification**
- Category: `Phone Numbers`
- Tools: TrueCaller, Spy Dialer
- Verify: Phone numbers found
- Identify: Carrier, location, owner name
- Check: Against other data points

**Step 13: Court and Criminal Records**
- Category: `Arrests, Inmate & Court Search`
- Tools: CourtListener, state court databases
- Search: Criminal records, civil cases
- Record: Any legal issues, judgments, arrests

**Step 14: Professional Credentials**
- Category: `Expert Search`
- Tools: Professional licensing databases
- Verify: Claimed certifications (CISSP, CEH, etc.)
- Search: Publications, conference presentations
- Validate: Educational background claims

### Phase 5: Timeline and Correlation

**Step 15: Historical Web Presence**
- Category: `Web History and cached websites`
- Tools: Wayback Machine, Archive.is
- Search: Personal websites, blogs
- Find: Deleted content, old profiles
- Timeline: Changes over time

**Step 16: Document Search**
- Category: `Document and Slides Search`
- Tools: Google (filetype:pdf), Scribd, SlideShare
- Search: Name + presentations, papers, documents
- Find: Conference talks, publications, reports
- Verify: Expertise claims

### Phase 7: Synthesis and Reporting

**Step 17: Create Timeline**
- Compile: All dated information
- Map: Life events, career progression
- Identify: Gaps, inconsistencies
- Verify: Claims against evidence

**Step 18: Network Map**
- Create: Visual map of connections
- Include: Family, colleagues, associates
- Identify: Key relationships
- Note: Patterns, common connections

**Step 19: Final Verification**
- Cross-reference: All data points
- Verify: Consistency across sources
- Flag: Discrepancies, red flags
- Document: Confidence levels for each finding

### Expected Outcomes

**Typical Findings:**
- Full name, age, date of birth
- Current and previous addresses
- Phone numbers and email addresses
- Social media profiles and usernames
- Employment history
- Family members and associates
- Educational background
- Professional credentials
- Property ownership
- Criminal/court records (if any)
- Digital footprint and online presence
- Photos and location history

**Time Estimate:** 4-8 hours for comprehensive investigation

---

## Example 2: Phishing Email Investigation

**Scenario:** You received a suspicious email claiming to be from your bank asking you to verify account information.

### Quick Analysis Workflow

**Step 1: Email Header Analysis**
- Extract: Full email headers
- Examine: Originating IP, routing, authentication
- Check: SPF, DKIM, DMARC results
- Record: Sending server, client information

**Step 2: Sender Email Verification**
- Category: `E-mail Search`
- Tools: EmailHippo, Have I Been Pwned
- Verify: Email address legitimacy
- Check: Domain matches claimed sender
- Search: Email in breach databases

**Step 3: Domain Investigation**
- Category: `Domain and IP Research`
- Tools: WHOIS, DNS lookup
- Research: When domain registered
- Check: Registrant information
- Compare: With legitimate bank domain
- Red Flag: Recently registered, privacy protection

**Step 4: Link Analysis**
- Category: `Link Checking`
- Tools: URL expanders, VirusTotal
- Expand: Shortened URLs without clicking
- Analyze: Destination domains
- Check: Against phishing databases
- Verify: SSL certificate validity

**Step 5: Content Verification**
- Category: `Fact Checking` + `Scam Emails`
- Search: Similar scam reports
- Compare: With known phishing templates
- Check: Grammar, formatting, logos
- Verify: Claims with actual bank

**Step 6: IP Geolocation**
- Category: `Domain and IP Research`
- Tools: IP lookup services
- Locate: Origin of sending server
- Compare: Expected bank server locations
- Red Flag: Foreign countries, VPN/proxy services

**Step 7: Historical Research**
- Category: `Web History and cached websites`
- Tools: Wayback Machine
- Check: Domain history
- Look for: Newly created vs established
- Verify: Domain age matches claim

**Step 8: Search for Similar Scams**
- Category: `Scam Emails` + `General Search`
- Search: Email subject line, sender
- Find: Other reports of same scam
- Check: Scam databases, forums

### Decision Matrix

**Phishing Indicators:**
- ✅ Urgent action required language
- ✅ Generic greetings ("Dear Customer")
- ✅ Suspicious sender domain
- ✅ Recently registered domain
- ✅ Links to different domain than claimed
- ✅ Requests for sensitive information
- ✅ Poor grammar/spelling
- ✅ Mismatched logos/branding

**Legitimate Email Indicators:**
- ✅ Established domain matching bank
- ✅ No urgent threats or deadlines
- ✅ Personalized greeting
- ✅ Links to official domains
- ✅ No request for credentials
- ✅ Professional formatting

**Time Estimate:** 30-60 minutes

---

## Example 3: Fake Social Media Profile Detection

**Scenario:** You suspect a social media profile is fake or catfishing.

### Investigation Workflow

**Step 1: Profile Picture Analysis**
- Category: `Image Search`
- Tools: TinEye, Google Reverse Image, Yandex
- Upload: Profile picture
- Find: Other uses of same image
- Red Flag: Stock photo, celebrity, different person

**Step 2: Image Metadata Check**
- Category: `Image Analysis`
- Tools: ExifTool, FotoForensics
- Download: Profile images (if possible)
- Extract: EXIF data, camera info
- Analyze: Error Level Analysis for editing
- Check: GPS coordinates if present

**Step 3: Account Age and Activity**
- Platform: Native tools
- Check: When account created
- Analyze: Posting frequency and patterns
- Review: Engagement (likes, comments, shares)
- Red Flag: New account, sporadic posting, low engagement

**Step 4: Friends/Followers Analysis**
- Examine: Number of connections
- Review: Profile quality of friends
- Check: Mutual connections
- Red Flag: Many fake-looking friends, random connections

**Step 5: Content Consistency**
- Review: All posts chronologically
- Check: Location tags consistency
- Analyze: Life events timeline
- Verify: Photos show same person
- Red Flag: Inconsistent stories, copied content

**Step 6: Cross-Platform Verification**
- Category: `Username Check`
- Tools: Knowem, social media searches
- Search: Same username on other platforms
- Compare: Information consistency
- Red Flag: No presence elsewhere, contradictory info

**Step 7: Biographical Verification**
- Category: `People Investigations`
- Verify: Claimed name, location, employer
- Search: Public records for person
- Check: School/employer websites
- Red Flag: No traces of person existing

**Step 8: Communication Pattern Analysis**
- Review: Message content and style
- Analyze: Response times
- Check: Language patterns
- Red Flag: Inconsistent language, odd hours, generic responses

**Step 9: Web History Search**
- Category: `Web History and cached websites`
- Tools: Wayback Machine
- Search: Any related websites, old profiles
- Check: Historical presence online
- Timeline: When person appeared online

**Step 10: Reverse Phone/Email Search**
- Category: `Phone Numbers` + `E-mail Search`
- Search: Any provided contact info
- Check: Against databases
- Verify: Matches claimed identity
- Red Flag: VOIP number, temp email, no matches

### Red Flags Summary

**High-Risk Indicators:**
- Profile picture is stock photo or stolen
- Brand new account with immediate friendship
- Inconsistent biographical information
- No presence on other platforms
- Refuses video calls
- Asks for money or sensitive information
- Too perfect (model-quality photos, amazing life)
- Limited photos, all professional quality
- No candid or casual photos
- Generic interests and posts

**Verification Indicators:**
- Original, unique photos
- Consistent story across platforms
- Long account history
- Real friends/family visible
- Tagged in others' photos
- Casual, candid photos
- Specific, detailed posts
- Verifiable biographical details

**Time Estimate:** 1-2 hours

---

## Example 4: Company Due Diligence

**Scenario:** Investigating "TechCorp Solutions Inc." before business partnership.

### Comprehensive Company Research

**Step 1: Corporate Registry Search**
- Category: `Company Research`
- Tools: OpenCorporates, state business registries
- Find: Registration details, status, registered agent
- Record: Formation date, company type, officers
- Verify: Company legally exists

**Step 2: Financial Research**
- Category: `Company Research`
- Tools: SEC EDGAR (if public), CrunchBase
- Find: Financial statements, funding rounds
- Review: Revenue, profitability, investors
- Red Flag: Financial irregularities, lawsuits

**Step 3: Domain and Web Infrastructure**
- Category: `Domain and IP Research`
- Tools: WHOIS, BuiltWith, Wappalyzer
- Research: Domain age, ownership
- Analyze: Technology stack, hosting
- Red Flag: New domain, inconsistent ownership

**Step 4: Executive Background Checks**
- Category: `People Investigations` + `Expert Search`
- Research: CEO, officers, key executives
- Verify: Claimed credentials, experience
- Search: Court records, previous companies
- LinkedIn: Employment history verification

**Step 5: Employee Research**
- Category: `Job Search Resources`
- Tools: LinkedIn, Glassdoor, Indeed
- Review: Employee count estimates
- Read: Company reviews, ratings
- Check: Hiring patterns, turnover
- Assess: Company culture, satisfaction

**Step 6: Social Media Presence**
- Category: `Major Social Networks`
- Review: Company profiles (LinkedIn, Twitter, Facebook)
- Analyze: Engagement, follower quality
- Check: Post consistency, customer interactions
- Verify: Matches claimed business model

**Step 7: News and Media Research**
- Category: `General Search` + `Specialty Search`
- Search: Company name + news
- Find: Press releases, articles, mentions
- Review: Controversies, achievements
- Timeline: Company milestones

**Step 8: Customer and Competitor Research**
- Category: `Similar Sites Search`
- Tools: SimilarWeb, competitor analysis tools
- Find: Similar companies, competitors
- Compare: Market position, offerings
- Verify: Claimed market share

**Step 9: Legal and Compliance**
- Category: `Arrests, Inmate & Court Search` (but for civil)
- Search: Federal and state court cases
- Find: Lawsuits (as plaintiff/defendant)
- Check: Regulatory actions, compliance issues
- Review: Intellectual property disputes

**Step 10: Technical Assessment**
- Category: `Code Search` + `Devices (IoT)`
- Search: Public code repositories
- Review: GitHub presence, contributions
- Check: Technology practices
- Assess: Security posture

**Step 11: Physical Verification**
- Category: `Real Estate` + `Geospatial Research`
- Verify: Claimed office locations
- Check: Property records, leases
- View: Street view, satellite imagery
- Confirm: Physical presence matches claims

**Step 12: Historical Changes**
- Category: `Web History and cached websites`
- Tools: Wayback Machine
- Review: Website evolution
- Check: Business model changes
- Note: Rebranding, pivots

### Risk Assessment Matrix

**Low Risk:**
- Established company (5+ years)
- Clear ownership structure
- Positive employee reviews
- Strong social media presence
- No significant litigation
- Verified physical locations
- Solid financial standing

**Medium Risk:**
- Newer company (1-5 years)
- Some negative reviews
- Limited public information
- Minor legal issues resolved
- Mixed financial performance

**High Risk:**
- Very new company (<1 year)
- Opaque ownership
- Poor/fake reviews
- No verifiable employees
- Active litigation
- Financial problems
- Misrepresented capabilities
- No physical presence

**Time Estimate:** 6-12 hours for thorough due diligence

---

## Example 5: Geolocation of Photo/Video

**Scenario:** You need to verify the location where a photo was taken.

### Geolocation Workflow

**Step 1: EXIF Data Extraction**
- Category: `Image Analysis`
- Tools: ExifTool, Metapicz, Jeffrey's Exif Viewer
- Extract: GPS coordinates if present
- Record: Camera model, timestamp, software
- Check: Has image been edited/stripped?

**If GPS Data Present:**
- Plot coordinates on map
- Verify with Google Earth/Street View
- Cross-reference with other elements
- **Skip to Step 8**

**If No GPS Data (Manual Geolocation):**

**Step 2: Identify Landmarks**
- Examine: Buildings, monuments, signs
- Note: Architectural style, materials
- Look for: Business names, street signs
- Record: Any text visible (language, writing system)

**Step 3: Reverse Image Search**
- Category: `Image Search`
- Tools: Google Images, Yandex (excellent for locations), TinEye
- Upload: Full image and cropped sections
- Find: Same location from different angles
- Discover: Location name, similar photos

**Step 4: Text and Signs Analysis**
- Identify: Language(s) on signs
- Category: `Language Tools`
- Translate: If foreign language
- Search: Business names, phone numbers
- Use: Phone area codes for region

**Step 5: Environmental Clues**
- Analyze: Vegetation, climate indicators
- Note: Architecture style (regional markers)
- Observe: Vehicle types, license plates
- Check: Power lines, infrastructure style
- Consider: Cultural markers

**Step 6: Shadow Analysis**
- Category: `Sun and lunar Tools`
- Tools: SunCalc, Shadowmap
- Analyze: Shadow direction and length
- Estimate: Time of day, season
- Narrow: Possible latitudes
- Verify: Claimed location/time

**Step 7: Satellite Comparison**
- Category: `Geospatial Research and Mapping Tools`
- Tools: Google Earth Pro, Sentinel Hub
- Search: Identified landmarks
- Compare: Angles, perspectives
- Match: Building layouts, geography
- Verify: Exact location

**Step 8: Street View Verification**
- Tools: Google Street View, Mapillary
- Navigate: To suspected location
- Match: Angles, features
- Verify: Current vs. photo appearance
- Note: Changes over time

**Step 9: Webcam Verification (if applicable)**
- Category: `Live Webcams & Streams`
- Search: Nearby webcams
- Compare: Current view with photo
- Verify: Weather, conditions
- Confirm: Recent vs old photo

**Step 10: Temporal Verification**
- Cross-reference: Weather data for location/date
- Check: Astronomical data (moon phase, etc.)
- Verify: Events happening in background
- Confirm: Timeline consistency

### Geolocation Confidence Levels

**High Confidence (Multiple Confirmations):**
- GPS EXIF data matches visual features
- Landmarks positively identified
- Street view matches precisely
- Shadow analysis confirms latitude/time
- Multiple independent verifications

**Medium Confidence (Some Verification):**
- Reverse image search finds similar location
- Landmarks suggest general area
- Regional markers consistent
- Limited verification possible

**Low Confidence (Educated Guess):**
- General region identified
- Architectural/environmental clues only
- No definitive landmarks
- Multiple possible locations

**Time Estimate:** 1-6 hours depending on complexity

---

## Example 6: Cryptocurrency Transaction Tracing

**Scenario:** Track a Bitcoin ransomware payment.

### Blockchain Investigation

**Step 1: Transaction Identification**
- Category: `Cryptocurrency Tracking`
- Tool: Blockchain.info, Blockchair
- Input: Bitcoin address or transaction ID
- Record: Amount, timestamp, fees
- Note: Input and output addresses

**Step 2: Wallet Analysis**
- Examine: All transactions for address
- Calculate: Total balance, activity pattern
- Identify: Related addresses
- Timeline: Activity history

**Step 3: Clustering Analysis**
- Tools: WalletExplorer, OXT.me
- Identify: Address clusters (same owner)
- Map: Related wallets
- Trace: Fund flows between clusters

**Step 4: Exchange Identification**
- Research: Known exchange addresses
- Check: If funds moved to exchange
- Identify: Which exchange
- Note: Potential cashout point

**Step 5: Mixing/Tumbler Detection**
- Identify: Use of mixing services
- Note: CoinJoin or similar techniques
- Assess: Difficulty of further tracking
- Consider: Alternative approaches

**Step 6: Pattern Analysis**
- Review: Similar ransomware campaigns
- Compare: Transaction patterns
- Link: To known threat actors
- Correlate: With other attacks

**Step 7: OSINT Correlation**
- Search: Bitcoin address in search engines
- Category: `Pastebins` + `Leaks`
- Find: Address mentions online
- Check: Forums, social media
- Discover: Attribution clues

**Step 8: Reporting**
- Document: Complete transaction trail
- Map: Visual flow diagram
- Report: To authorities if applicable
- Share: With security community (carefully)

**Time Estimate:** 2-4 hours

---

## Example 7: Disinformation Campaign Investigation

**Scenario:** Analyze coordinated inauthentic behavior on social media.

### Network Analysis Workflow

**Step 1: Identify Seed Accounts**
- Category: `Real-Time Search, Social Media Search`
- Find: Accounts spreading narrative
- Record: Usernames, posting patterns
- Note: First instances of content

**Step 2: Content Analysis**
- Collect: Sample of posts/tweets
- Analyze: Language, hashtags, URLs
- Identify: Common phrases, themes
- Timeline: Spread pattern

**Step 3: Account Characteristics**
- Category: Platform-specific tools
- Check: Account creation dates
- Analyze: Follower/following ratios
- Review: Posting frequency
- Red Flags: Bot-like behavior

**Step 4: Network Mapping**
- Map: Retweet/share networks
- Identify: Amplification patterns
- Find: Central nodes, hubs
- Detect: Coordinated activity

**Step 5: Profile Picture Analysis**
- Category: `Image Search`
- Reverse search: Profile pictures
- Identify: Stock photos, AI-generated faces
- Find: Reused images

**Step 6: Historical Analysis**
- Category: `Web History` + Social media
- Check: Previous account activity
- Identify: Topic shifts, dormancy
- Detect: Repurposed accounts

**Step 7: Cross-Platform Research**
- Category: `Username Check` + Multiple platforms
- Search: Same usernames elsewhere
- Identify: Coordinated multi-platform campaigns
- Map: Full network

**Step 8: Attribution Research**
- Analyze: Language patterns, timezones
- Research: Previous similar campaigns
- Check: Known threat actors
- Consider: Geopolitical context

**Time Estimate:** 8-16 hours for comprehensive analysis

---

## Example 8: Data Leak Impact Assessment

**Scenario:** Your organization's data may have been in a breach. Assess the impact.

### Breach Investigation

**Step 1: Leak Identification**
- Category: `Leaks`
- Tools: Have I Been Pwned, Dehashed
- Search: Company domain emails
- Identify: Which breach(es)
- Record: Breach date, data types

**Step 2: Pastebin Monitoring**
- Category: `Pastebins`
- Tools: Pastebin search engines
- Search: Company name, domain
- Find: Posted credentials, data
- Document: Exposure scope

**Step 3: Credential Verification**
- Test: Sample credentials (safely)
- Assess: Still valid vs changed
- Identify: High-risk accounts
- Priority: Admin, sensitive access

**Step 4: Dark Web Research**
- (Use appropriate tools and access methods)
- Search: Data marketplace listings
- Check: Forums for company mentions
- Assess: Data being sold/traded

**Step 5: Public Exposure Assessment**
- Category: `General Search` + `Code Search`
- Search: Unique company identifiers
- Check: GitHub, public repos
- Find: Accidentally exposed credentials

**Step 6: Impact Analysis**
- Map: What data was exposed
- Identify: Affected individuals
- Assess: Compliance implications (GDPR, etc.)
- Determine: Notification requirements

**Step 7: Attribution Research**
- Research: Known threat actors
- Check: Claim of responsibility
- Review: Breach reports, news
- Understand: Attack vectors

**Step 8: Remediation**
- Force password resets
- Revoke compromised credentials
- Implement additional monitoring
- Notify affected parties

**Time Estimate:** 4-8 hours initial assessment

---

## Tips for All Workflows

### Documentation Best Practices

1. **Screenshot Everything**
   - Capture URLs, results, profiles
   - Note timestamp on screenshots
   - Save page archives

2. **Maintain Investigation Log**
   ```
   Date/Time: [timestamp]
   Tool: [tool name and URL]
   Query: [what you searched]
   Results: [summary]
   Significance: [why it matters]
   Next Steps: [follow-up needed]
   ```

3. **Chain of Custody**
   - Document source of all information
   - Record when and where found
   - Note any modifications made
   - Maintain evidence integrity

4. **Cross-Reference**
   - Verify with multiple sources
   - Note confidence levels
   - Flag contradictions
   - Document uncertainty

### Legal and Ethical Reminders

- Obtain proper authorization
- Respect privacy laws
- Follow platform terms of service
- Don't access unauthorized systems
- Protect sensitive information
- Consider operational security
- Document methodology
- Be prepared to explain findings

### Efficiency Tips

- Start broad, narrow down
- Use multiple tools in parallel
- Bookmark frequently used resources
- Create templates for common searches
- Automate where possible (legally)
- Take breaks on long investigations
- Collaborate when appropriate
- Know when to stop

---

*These workflows are examples only. Adjust based on specific investigation needs, available tools, and legal/ethical constraints.*
