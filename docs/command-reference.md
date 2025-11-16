# OSINT Command Reference Guide

## Complete Search Operator and Command Reference

This guide provides practical commands, operators, and syntax for effective OSINT investigations using tools from the OSINT Team Links collection.

---

## Table of Contents

1. [Google Search Operators](#google-search-operators)
2. [Social Media Search Commands](#social-media-search-commands)
3. [Domain and IP Research](#domain-and-ip-research)
4. [Image Search Techniques](#image-search-techniques)
5. [Boolean Operators](#boolean-operators)
6. [Email and Phone Search](#email-and-phone-search)
7. [GitHub and Code Search](#github-and-code-search)
8. [Cryptocurrency Investigation](#cryptocurrency-investigation)
9. [Geolocation Commands](#geolocation-commands)
10. [Web Archive Queries](#web-archive-queries)

---

## Google Search Operators

### Basic Operators

#### site:
**Purpose:** Limit search to specific website or domain

**Syntax:**
```
site:domain.com search term
```

**Examples:**
```
site:linkedin.com "John Smith" cybersecurity
site:gov security breach 2024
site:edu climate change research
site:github.com API key exposed
```

**Use Cases:**
- Find person's LinkedIn profile
- Search government documents
- Academic research
- Find information on specific sites

---

#### filetype: (or ext:)
**Purpose:** Search for specific file types

**Syntax:**
```
filetype:extension search term
```

**Examples:**
```
filetype:pdf annual report 2024
filetype:xlsx budget
filetype:ppt cybersecurity training
filetype:doc confidential
filetype:csv email list
```

**Common File Types:**
- pdf, doc, docx, xls, xlsx, ppt, pptx
- csv, txt, xml, json
- sql, db, log

**Use Cases:**
- Find documents and reports
- Discover spreadsheets
- Locate presentations
- Find configuration files (caution: may expose sensitive data)

---

#### intitle:
**Purpose:** Search for terms in page title

**Syntax:**
```
intitle:"exact phrase"
intitle:word
```

**Examples:**
```
intitle:"index of" confidential
intitle:login password
intitle:"employee directory"
intitle:admin panel
```

**Use Cases:**
- Find specific page types
- Locate admin panels (security research)
- Find directory listings
- Discover databases

---

#### allintitle:
**Purpose:** All search terms must appear in title

**Syntax:**
```
allintitle:word1 word2 word3
```

**Examples:**
```
allintitle:conference 2024 cybersecurity
allintitle:annual report financial
```

---

#### inurl:
**Purpose:** Search for terms in URL

**Syntax:**
```
inurl:term
```

**Examples:**
```
inurl:admin
inurl:login
inurl:profile id=12345
inurl:user
```

**Use Cases:**
- Find specific page structures
- Identify URL patterns
- Locate user profiles
- Security research

---

#### allinurl:
**Purpose:** All terms must appear in URL

**Syntax:**
```
allinurl:word1 word2
```

**Examples:**
```
allinurl:admin panel
allinurl:user profile
```

---

#### intext:
**Purpose:** Search for term in page body text

**Syntax:**
```
intext:"exact phrase"
```

**Examples:**
```
intext:"phone number" "John Smith"
intext:"email" site:company.com
intext:password inurl:login
```

---

#### cache:
**Purpose:** View Google's cached version of page

**Syntax:**
```
cache:url.com
```

**Examples:**
```
cache:example.com
cache:example.com/specific-page
```

**Use Cases:**
- View deleted content
- See previous versions
- Bypass current restrictions
- Evidence preservation

---

#### related:
**Purpose:** Find sites similar to given URL

**Syntax:**
```
related:domain.com
```

**Examples:**
```
related:nytimes.com
related:github.com
related:amazon.com
```

**Use Cases:**
- Competitor research
- Find alternatives
- Discover similar resources

---

#### info:
**Purpose:** Get information about a URL

**Syntax:**
```
info:domain.com
```

**Examples:**
```
info:example.com
```

---

### Advanced Combinations

#### Exact Phrase Matching
**Syntax:**
```
"exact phrase here"
```

**Examples:**
```
"John Michael Smith" "San Francisco"
"Chief Security Officer" site:linkedin.com
"data breach" "2024" filetype:pdf
```

---

#### Exclude Terms (-)
**Syntax:**
```
search term -excluded
```

**Examples:**
```
jaguar -car -automobile
python -snake -programming
paris -hilton
smith -will -jada
```

**Use Cases:**
- Remove irrelevant results
- Narrow searches
- Exclude common false positives

---

#### Wildcard (*)
**Syntax:**
```
"phrase * phrase"
```

**Examples:**
```
"John * Smith" California
"* vulnerability disclosure"
"CEO of * Corp"
```

**Use Cases:**
- Unknown middle names
- Variable phrases
- Pattern matching

---

#### Number Ranges (..)
**Syntax:**
```
term 2020..2024
$100..$500
```

**Examples:**
```
"data breach" 2020..2024
camera $200..$400
"born" 1980..1990
```

---

#### OR Operator
**Syntax:**
```
term1 OR term2
```

**Examples:**
```
"John Smith" OR "J. Smith"
cybersecurity OR infosec
linkedin.com OR twitter.com "John Smith"
```

**Note:** OR must be in CAPS

---

### Complex Queries

#### Example 1: Find Person's Documents
```
"John Smith" (filetype:pdf OR filetype:doc) site:edu
```

#### Example 2: Security Research
```
intitle:"index of" intext:"password" filetype:txt
```

#### Example 3: Company Research
```
site:linkedin.com "Google" "Software Engineer" "San Francisco"
```

#### Example 4: Email Pattern Discovery
```
site:company.com (intext:"@company.com" OR intext:"email")
```

#### Example 5: Conference Presentations
```
"John Smith" (filetype:ppt OR filetype:pdf) cybersecurity 2024
```

#### Example 6: Government Records
```
site:gov "John Smith" (filetype:pdf OR filetype:doc)
```

---

## Social Media Search Commands

### Twitter (X) Advanced Search

**Note:** Use Twitter's Advanced Search interface or these URL parameters

#### Search by User
```
from:username keyword
to:username
@username
```

**Examples:**
```
from:elonmusk tesla
to:support help
@verified announcement
```

---

#### Search by Date
```
since:YYYY-MM-DD
until:YYYY-MM-DD
```

**Examples:**
```
cybersecurity since:2024-01-01
"data breach" since:2024-01-01 until:2024-12-31
```

---

#### Search by Engagement
```
min_retweets:100
min_faves:50
min_replies:10
```

**Examples:**
```
cybersecurity min_retweets:100
"breaking news" min_faves:1000
```

---

#### Filter by Media
```
filter:media (any media)
filter:images
filter:videos
filter:links
```

**Examples:**
```
protest filter:images
tutorial filter:videos
"news article" filter:links
```

---

#### Location-Based
```
near:city within:15mi
geocode:latitude,longitude,radius
```

**Examples:**
```
fire near:"San Francisco" within:15mi
event geocode:37.7749,-122.4194,10km
```

---

#### Sentiment
```
:) or :( for positive/negative
?
```

**Examples:**
```
"customer service" :(
"new product" :)
```

---

#### Complex Twitter Query Example
```
from:username since:2024-01-01 until:2024-12-31 filter:images min_retweets:10
```

---

### Facebook Search

**Note:** Facebook has limited Graph Search. Use these approaches:

#### Manual URL Construction
```
https://www.facebook.com/search/top?q=search%20term
```

**Search Types:**
- `/search/people?q=name` - People
- `/search/posts?q=term` - Posts
- `/search/pages?q=term` - Pages
- `/search/places?q=location` - Places
- `/search/groups?q=term` - Groups
- `/search/events?q=event` - Events

---

#### Location-Based Search
```
Posts from [location]
People who live in [city]
Pages liked by people in [location]
```

---

### LinkedIn Search

#### Boolean Search in LinkedIn
```
"Exact Title" AND (skill1 OR skill2)
"Chief Security Officer" AND (CISSP OR CISM)
Software Engineer AND Python NOT Junior
```

**Operators:**
- AND, OR, NOT (must be CAPS)
- "Exact phrase"
- Parentheses for grouping

---

#### LinkedIn URL Searches
```
site:linkedin.com/in "John Smith" "San Francisco"
site:linkedin.com/company "cybersecurity"
```

---

### Instagram Search

#### Hashtag Search
```
#hashtag (in Instagram app/web)
```

#### Location Search
```
Search by location name in Instagram
```

#### Username Search
```
@username
```

**Via Google:**
```
site:instagram.com "username"
site:instagram.com inurl:username
```

---

### Reddit Search

#### Subreddit-Specific
```
subreddit:name keyword
```

**Examples:**
```
subreddit:cybersecurity news
subreddit:OSINT tools
```

---

#### By User
```
author:username
```

**Example:**
```
author:username cybersecurity
```

---

#### By Domain
```
site:reddit.com domain.com
url:domain.com
```

---

#### Google for Reddit
```
site:reddit.com "search term"
site:reddit.com/r/subreddit "keyword"
```

---

## Domain and IP Research

### WHOIS Lookup

**Command Line (if available):**
```bash
whois domain.com
whois xxx.xxx.xxx.xxx
```

**Web-Based:**
- Enter domain or IP in WHOIS tools from "Domain and IP Research" category

**Information Retrieved:**
- Registrant information
- Registration date
- Expiration date
- Name servers
- Registrar
- Historical WHOIS data

---

### DNS Lookup

#### Basic DNS Query
```bash
nslookup domain.com
```

#### DNS Record Types
```
A record - IPv4 address
AAAA record - IPv6 address
MX record - Mail servers
NS record - Name servers
TXT record - Text records (SPF, DKIM, verification)
CNAME record - Canonical name (aliases)
SOA record - Start of authority
```

**Web Tools:**
- Use DNS lookup tools from "Domain and IP Research" category
- Query specific record types

---

### Subdomain Enumeration

**Google Dorking:**
```
site:*.domain.com
site:*.domain.com -www
```

**Web Tools:**
- Use subdomain enumeration tools from category
- Check: DNSDumpster, Sublist3r results

---

### SSL Certificate Search

**查询 SSL 证书:**
- crt.sh search: `%.domain.com`
- Censys: SSL certificate search
- Shodan: ssl.cert.subject.cn:"domain.com"

---

### Reverse IP Lookup

**Find other sites on same IP:**
```
Search: "reverse IP lookup" tools
Enter: IP address
Result: Other domains on same server
```

---

### Port Scanning (Use Responsibly)

**Shodan Queries:**
```
hostname:domain.com
net:xxx.xxx.xxx.0/24
port:443
org:"Organization Name"
product:"Apache"
```

**Examples:**
```
hostname:example.com port:22
org:"Company Name" product:"nginx"
```

---

## Image Search Techniques

### Reverse Image Search

**Google Images:**
1. Go to images.google.com
2. Click camera icon
3. Upload image or paste URL
4. Review results

**TinEye:**
1. Go to tineye.com
2. Upload or paste URL
3. Sorts by: Most changed, Oldest, Newest, Biggest

**Yandex (often best for locations):**
1. Go to yandex.com/images
2. Upload image
3. Often superior for geolocation

---

### Image Metadata Extraction

**ExifTool (command line):**
```bash
exiftool image.jpg
exiftool -a -G1 image.jpg (all metadata)
exiftool -gps:all image.jpg (GPS only)
```

**Web-Based:**
- Upload to Metapicz, Jeffrey's Exif Viewer
- Check: GPS, camera, timestamp, software

---

### Image Search by Feature

**Google Images Advanced:**
```
Usage rights: Labeled for reuse
Size: Large/Medium/Icon
Color: Specific color
Type: Face, Photo, Clip art, Line drawing
Time: Past 24 hours, week, month, year
```

---

### Finding Original Source

**Workflow:**
1. Reverse image search (TinEye for oldest)
2. Sort by "Oldest" to find original
3. Check metadata for creator info
4. Search watermarks/signatures
5. Verify with multiple engines

---

## Boolean Operators

### AND
**Purpose:** All terms must appear

**Syntax:**
```
term1 AND term2 AND term3
```

**Examples:**
```
cybersecurity AND "data breach" AND 2024
"John Smith" AND California AND engineer
```

**Note:** Google assumes AND by default, but useful in other platforms

---

### OR
**Purpose:** Either term can appear

**Syntax:**
```
term1 OR term2
```

**Examples:**
```
"John Smith" OR "J. Smith" OR "John M. Smith"
cybersecurity OR infosec OR "information security"
linkedin.com OR twitter.com "username"
```

**Note:** Must be in CAPS for most search engines

---

### NOT (or -)
**Purpose:** Exclude terms

**Syntax:**
```
term1 NOT term2
term1 -term2 (Google)
```

**Examples:**
```
jaguar NOT car
apple -fruit -iphone
smith NOT will NOT jada
```

---

### Grouping with Parentheses
**Purpose:** Control operator precedence

**Syntax:**
```
(term1 OR term2) AND term3
```

**Examples:**
```
("John Smith" OR "J. Smith") AND cybersecurity
(CEO OR "Chief Executive") AND (tech OR technology)
site:(linkedin.com OR twitter.com) "username"
```

---

### Proximity Operators

**Google:** No native proximity search

**Other Engines:**
```
term1 NEAR:n term2 (Bing)
term1 AROUND(n) term2
```

---

### Complex Boolean Example

```
(cybersecurity OR infosec OR "information security") AND
("data breach" OR "security incident") AND
(2024 OR 2023) AND
site:gov NOT site:mil
```

---

## Email and Phone Search

### Email Pattern Discovery

**Google Search:**
```
site:company.com "@company.com"
site:company.com intext:"email" OR intext:"contact"
"@company.com" filetype:pdf
```

**Common Patterns:**
```
firstname.lastname@company.com
firstname@company.com
flastname@company.com
f.lastname@company.com
```

---

### Email Validation

**Syntax Check:**
- Valid format: user@domain.tld
- No spaces, proper @ and domain

**MX Record Verification:**
- Check domain has mail servers
- Use DNS lookup for MX records

**SMTP Verification:**
- Use email verification tools
- Check if mailbox exists (carefully, may alert)

---

### Breach Checking

**Have I Been Pwned:**
```
Enter: email@domain.com
Check: Which breaches
Review: What data exposed
```

---

### Phone Number Search

**Reverse Lookup:**
```
"XXX-XXX-XXXX"
"(XXX) XXX-XXXX"
XXXXXXXXXX
+1XXXXXXXXXX
```

**Carrier Identification:**
- Use phone lookup tools
- Identify: Carrier, line type, location

**Area Code Research:**
```
Search: "XXX area code"
Find: Geographic location
Note: Mobile numbers may not match location
```

---

## GitHub and Code Search

### GitHub Search

**Search Repositories:**
```
repo:username/reponame search_term
user:username language:python
org:organization topic:security
```

**Search Code:**
```
"API_KEY" language:javascript
password extension:env
filename:config.json "database"
```

**Search Issues/PRs:**
```
is:issue is:open label:bug
is:pr author:username
```

**Search Commits:**
```
committer:username "fix bug"
author-date:>2024-01-01
```

---

### Code Search Operators

**GitHub:**
```
filename:config
path:src/main/
extension:py
language:javascript
size:>1000
```

**Examples:**
```
filename:.env "PASSWORD"
extension:sql "CREATE TABLE"
language:python "import requests"
path:config/ "api_key"
```

---

### Finding Exposed Secrets (Ethical Use Only)

```
"API_KEY" OR "api_key" language:javascript
filename:.env "DB_PASSWORD"
extension:json "password"
"-----BEGIN PRIVATE KEY-----"
```

**⚠️ Warning:** Report responsibly. Do not exploit.

---

### SearchCode.com Queries

**Syntax:**
```
Search term (supports regex)
Filter by language
Filter by source (GitHub, GitLab, etc.)
```

---

## Cryptocurrency Investigation

### Bitcoin Address Lookup

**Blockchain.info:**
```
https://www.blockchain.com/btc/address/[ADDRESS]
```

**BlockCypher:**
```
https://live.blockcypher.com/btc/address/[ADDRESS]
```

**Information Retrieved:**
- Balance
- Total received
- Total sent
- Number of transactions
- Transaction history

---

### Transaction Tracking

**查询交易:**
```
https://www.blockchain.com/btc/tx/[TXID]
```

**Analyze:**
- Input addresses
- Output addresses
- Amount transferred
- Fee
- Timestamp
- Confirmations

---

### Ethereum Address Lookup

**Etherscan:**
```
https://etherscan.io/address/[ADDRESS]
```

**Information:**
- ETH balance
- Token balances (ERC-20, ERC-721)
- Transaction history
- Internal transactions
- Contract interactions

---

### Search for Address Mentions

**Google:**
```
"bitcoin_address_here"
"ethereum_address_here" site:reddit.com
```

**Pastebin Search:**
```
Search pastebins for address
May reveal context of use
```

---

## Geolocation Commands

### GPS Coordinate Formats

**Decimal Degrees (DD):**
```
37.7749, -122.4194
```

**Degrees, Minutes, Seconds (DMS):**
```
37°46'29.6"N 122°25'09.8"W
```

**Conversion:**
- Use coordinate conversion tools
- Google Maps accepts both formats

---

### Google Earth Pro

**Search:**
```
Enter: Coordinates or address
Use: Layers for additional info
Historical Imagery: View different dates
Measure: Distance and area tools
```

---

### Plus Codes

**Format:**
```
849VCWC8+R9 (location code)
```

**Use:**
```
Search in Google Maps
Identifies precise locations worldwide
```

---

### Shadow Analysis

**SunCalc.org:**
```
Enter: Location and date
See: Sun position, shadow direction
Use: Verify photo time/location
```

---

### Webcam Search

**Search by Location:**
```
site:webcam-site.com "city name"
"live webcam" "location"
```

---

## Web Archive Queries

### Wayback Machine

**URL Format:**
```
https://web.archive.org/web/*/domain.com
https://web.archive.org/web/[TIMESTAMP]/domain.com
```

**Timestamp Format:**
```
YYYYMMDDhhmmss
20240101000000 (Jan 1, 2024, midnight)
```

**CDX API (Advanced):**
```
http://web.archive.org/cdx/search/cdx?url=domain.com&output=json
```

**Parameters:**
- `url=` - URL to search
- `matchType=` - exact, prefix, host, domain
- `from=` and `to=` - Date range (YYYYMMDD)
- `output=` - json, csv
- `limit=` - Number of results

---

### Archive.is (Archive.today)

**Search:**
```
https://archive.is/domain.com
```

**Create Archive:**
```
Submit URL to archive.is
Get permanent snapshot
```

---

### Google Cache

**Search:**
```
cache:domain.com/page
```

**Direct URL:**
```
https://webcache.googleusercontent.com/search?q=cache:domain.com
```

---

## Regular Expressions for Searches

### Email Addresses
```regex
\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b
```

### Phone Numbers (US)
```regex
\b\d{3}[-.]?\d{3}[-.]?\d{4}\b
(\(\d{3}\)\s*\d{3}[-.]?\d{4})
```

### IP Addresses
```regex
\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b
```

### Bitcoin Addresses
```regex
\b[13][a-km-zA-HJ-NP-Z1-9]{25,34}\b (Legacy)
\bbc1[a-zA-HJ-NP-Z0-9]{39,59}\b (SegWit)
```

### URLs
```regex
https?://[^\s]+
```

### Credit Cards
```regex
\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b
```

**⚠️ Use responsibly and legally**

---

## Platform-Specific Tips

### LinkedIn
- Use quotes for exact job titles
- Boolean operators work (AND, OR, NOT in CAPS)
- Combine with location filters
- Use filters sidebar for advanced options

### Twitter/X
- Combine multiple operators for precision
- Use since: and until: for date ranges
- Filter by engagement for popular tweets
- Use from: and to: for specific users

### Reddit
- Use Google: `site:reddit.com/r/subreddit topic`
- Pushshift API (if available) for deleted content
- Search by author: `author:username`
- Search by domain: `site:reddit.com url:domain.com`

### Facebook
- Limited search API
- Use Facebook's built-in filters
- Search by location, date, person tags
- Graph Search alternatives via third-party tools

### Instagram
- Hashtag and location-based
- Use web scraping tools carefully (TOS)
- Google: `site:instagram.com username`

---

## Quick Reference Cheat Sheet

| Operator | Purpose | Example |
|----------|---------|---------|
| site: | Search specific site | `site:linkedin.com "John Smith"` |
| filetype: | Find file types | `filetype:pdf cybersecurity` |
| intitle: | Search page titles | `intitle:admin login` |
| inurl: | Search URLs | `inurl:profile id=` |
| "exact" | Exact phrase | `"John Michael Smith"` |
| - | Exclude term | `jaguar -car` |
| OR | Either term | `cat OR dog` |
| * | Wildcard | `"John * Smith"` |
| .. | Number range | `2020..2024` |
| from: | Twitter user (tweets from) | `from:username` |
| since: | Twitter date | `since:2024-01-01` |
| filter: | Twitter media filter | `filter:images` |

---

## Best Practices

### 1. Start Broad, Then Narrow
```
Search 1: "John Smith"
Search 2: "John Smith" California
Search 3: "John Smith" California cybersecurity
Search 4: "John Smith" California cybersecurity site:linkedin.com
```

### 2. Use Multiple Search Engines
- Google for general
- Bing for different results
- DuckDuckGo for privacy
- Yandex for images/Cyrillic content
- Baidu for Chinese content

### 3. Combine Operators
```
site:linkedin.com ("John Smith" OR "J. Smith") (cybersecurity OR infosec) California
```

### 4. Document Your Queries
- Save successful queries
- Note date and time of search
- Record results count
- Screenshot evidence

### 5. Respect Rate Limits
- Don't overload search APIs
- Use responsibly
- Consider terms of service
- Avoid automated scraping without permission

---

## Legal and Ethical Reminders

- ✅ Use for authorized investigations only
- ✅ Respect privacy laws and regulations
- ✅ Follow platform terms of service
- ✅ Obtain proper authorization
- ❌ Don't access unauthorized systems
- ❌ Don't violate CFAA or similar laws
- ❌ Don't use for harassment or stalking
- ❌ Don't exploit discovered vulnerabilities

---

**For complete tool listings, see README.md in the root directory.**
**For investigation workflows using these commands, see workflow-examples.md.**
**For category descriptions, see category-reference.md.**
