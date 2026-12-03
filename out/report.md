# Lookout scraper report

Run: 2026-12-03 08:36 PT (approx) · 26 ok · 6 failed · 89 postings

| Company | Method | Status | Postings | Detail / error | Secs |
|---|---|---|---|---|---|
| Kaiser Permanente | browser | ok | 14 | browser: http 200, 74 links, 2 json responses, title 'Search our Job Opportunities at Kaiser Permanente' | 9.5 |
| Intuit | browser | ok | 16 | browser: http 200, 112 links, 15 json responses, title 'Explore Careers at Intuit / Open Positions Available' | 23.6 |
| Qualcomm | browser (api fallback) | ok | 5 | eightfold api failed: HTTPError: 403 Client Error: FORBIDDEN for url: https://careers.qualcomm.com/api/apply/v2/jobs?domain=qualcomm.com&query=intern&start=0&num=100 | 7.5 |
| ResMed | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://resmed.wd3.myworkdayjobs.com/wday/cxs/resmed/ResMed_External_Careers/jobs / browser: blocked or  | 12.7 |
| Shield AI | lever | ok | 0 | api: 0 jobs checked | 0.0 |
| ServiceNow | smartrecruiters | ok | 0 | api: 0 jobs checked | 0.4 |
| Teradata | browser | ok | 7 | browser: http 200, 207 links, 9 json responses, title 'Search Careers at Teradata' | 7.8 |
| General Atomics | browser | ok | 10 | browser: http 200, 52 links, 3 json responses, title 'Search Jobs at General Atomics and Affiliated Companies' | 8.4 |
| Viasat | browser | ok | 10 | browser: http 200, 61 links, 22 json responses, title 'Viasat Careers' | 9.1 |
| Drata | ashby | ok | 0 | api: 4 jobs checked | 0.0 |
| Cordial | greenhouse | ok | 0 | api: 9 jobs checked | 0.1 |
| ClickUp | ashby | ok | 0 | api: 50 jobs checked | 0.1 |
| Scripps Health | browser | ok | 0 | browser: http 200, 58 links, 4 json responses, title 'Scripps Health Careers – Job Search Results' | 10.5 |
| Illumina | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://illumina.wd1.myworkdayjobs.com/wday/cxs/illumina/illumina-universityrecruiting/jobs / browser: b | 9.5 |
| Turquoise Health | browser (api fallback) | ok | 0 | ashby api failed: HTTPError: 404 Client Error: Not Found for url: https://api.ashbyhq.com/posting-api/job-board/turquoisehealth | 9.5 |
| Cortica | greenhouse | ok | 0 | api: 44 jobs checked | 0.1 |
| Aya Healthcare | browser | failed | 0 | browser: blocked or error page (http 403, 2 links, 0 json responses, title 'Just a moment...') | 6.8 |
| Dexcom | browser (api fallback) | ok | 1 | eightfold api failed: HTTPError: 403 Client Error: FORBIDDEN for url: https://careers.dexcom.com/api/apply/v2/jobs?domain=dexcom.com&query=intern&start=0&num=100 | 7.7 |
| LPL Financial | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://lplfinancial.wd1.myworkdayjobs.com/wday/cxs/lplfinancial/University/jobs / browser: blocked or e | 10.7 |
| Experian | smartrecruiters | ok | 3 | api: 64 jobs checked | 0.3 |
| Petco | browser | ok | 2 | browser: http 200, 49 links, 32 json responses, title 'Search our Job Opportunities at Petco' | 12.0 |
| SDCCU | browser | ok | 0 | browser: http 200, 240 links, 11 json responses, title 'Work for San Diego’s BEST Credit Union and BEST Place to Wor' | 11.7 |
| Navy Federal | browser | ok | 14 | browser: http 200, 109 links, 7 json responses, title 'Search Jobs - Navy Federal Credit Union Careers' | 9.4 |
| Axos | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://axos.wd5.myworkdayjobs.com/wday/cxs/axos/Axos/jobs / browser: blocked or error page (http 429, 0 | 10.0 |
| Trust+Will | greenhouse | ok | 0 | api: 2 jobs checked | 0.1 |
| Clear Street | greenhouse | ok | 1 | api: 30 jobs checked | 0.1 |
| Schwab | browser | ok | 6 | browser: http 200, 66 links, 3 json responses, title 'Search our Job Opportunities at Charles Schwab' | 9.5 |
| In-N-Out | browser | failed | 0 | browser: page asks for a login (title: Login / In-N-Out) | 6.8 |
| Reef | browser | ok | 0 | browser: http 200, 3 links, 15 json responses, title 'Career Center / Recruitment' | 9.0 |
| WD-40 | browser | ok | 0 | browser: http 200, 111 links, 4 json responses, title 'Current Opportunities - WD-40 Company' | 6.1 |
| Karl Strauss | browser | ok | 0 | browser: http 200, 12 links, 15 json responses, title 'Job Opportunities' | 9.0 |
| AleSmith | browser | ok | 0 | browser: http 200, 78 links, 8 json responses, title 'Career Opportunities / AleSmith Brewing Company' | 31.6 |

## Kaiser Permanente
- Internships ·  ·  · https://www.kaiserpermanentejobs.org/internships
- Consulting Master's Intern · Pleasanton, CA, Remote, Temporary, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pleasanton/consulting-master-s-intern/641/103448377008
- Pharmacy Intern · Redwood City, CA, Onsite, Regular, Call-in/On-Call, Day shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/redwood-city/pharmacy-intern/641/104121166272
- Pharmacy Intern · San Jose, CA, Onsite, Regular, Call-in/On-Call, Evening shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/san-jose/pharmacy-intern/641/103704297264
- Pharmacy Intern · Sacramento, CA, Onsite, Regular, Call-in/On-Call, Evening shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/sacramento/pharmacy-intern/641/103576516784
- Consulting Bachelor's Intern · Pasadena, CA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pasadena/consulting-bachelor-s-intern/641/103232041456
- Consulting Master's Intern · Pasadena, CA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pasadena/consulting-master-s-intern/641/103232041440
- Cybersecurity Master's Intern · Pasadena, CA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pasadena/cybersecurity-master-s-intern/641/103276809584
- Intern Pharmacist · Los Angeles, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/los-angeles/intern-pharmacist/641/98719524864
- Intern Pharmacist · Victorville, CA, Onsite, Regular, Part-time, Variable shift, 16 hours ·  · https://www.kaiserpermanentejobs.org/job/victorville/intern-pharmacist/641/104104299216
- Intern Pharmacist · Baldwin Park, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/baldwin-park/intern-pharmacist/641/104104298160
- Intern Pharmacist · Fontana, CA, Onsite, Regular, Part-time, Variable shift, 16 hours ·  · https://www.kaiserpermanentejobs.org/job/fontana/intern-pharmacist/641/104010787616
- Intern Pharmacist · Panorama City, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/panorama-city/intern-pharmacist/641/102658456928
- Intern Pharmacist PT24 · Los Angeles, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/los-angeles/intern-pharmacist-pt24/641/99721284064

## Intuit
- Internships ·  ·  · https://www.intuit.com/careers/programs/internships/
- Summer 2027 Product Manager Intern · Multiple Locations ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-product-manager-intern/27595/100620927632
- Summer 2027: Product Design Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-product-design-intern/27595/100620927648
- Summer 2027: AI Science Intern · Multiple Locations ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-ai-science-intern/27595/100620927536
- Summer 2027: Cybersecurity Compliance Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-cybersecurity-compliance-intern/27595/101955844192
- Summer 2027: MBA Strategic Finance Intern, GBSG · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-gbsg/27595/101319962576
- Summer 2027: Technical Compliance Manager Intern · San Diego, California ·  · https://jobs.intuit.com/job/san-diego/summer-2027-technical-compliance-manager-intern/27595/101632992496
- Summer 2027: PhD AI Research Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-phd-ai-research-intern/27595/100620927776
- Summer 2027: MBA Finance Strategy Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-finance-strategy-intern/27595/101319972336
- Summer 2027: MS Fraud & Risk Intern · Multiple Locations ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-ms-fraud-and-risk-intern/27595/100620927744
- Summer 2027: Technical Program Manager (TPM) Intern · Multiple Locations ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-technical-program-manager-tpm-intern/27595/100620927664
- Summer 2027: MBA Strategic Finance Intern, Consumer Group · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-consumer-group/27595/101319962560
- Summer 2027: Strategic MBA Finance Intern, Consumer Group · San Diego, California ·  · https://jobs.intuit.com/job/san-diego/summer-2027-strategic-mba-finance-intern-consumer-group/27595/101319962544
- Summer 2027: MBA Product Marketing Intern, Payments · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-product-marketing-intern-payments/27595/101313094448
- Summer 2027: MBA Strategic Sourcing Intern, Technology · San Diego, California ·  · https://jobs.intuit.com/job/san-diego/summer-2027-mba-strategic-sourcing-intern-technology/27595/101062769088
- Summer 2027: MBA Strategic Finance Intern, Tech Eco · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-tech-eco/27595/101319962624

## Qualcomm
- Finance & Accounting Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446721159170
- Wireless Systems Engineering Internship - Summer 2027 · San Diego, California, United States of America; Boxborough, Massachusetts, United States of America; New Jersey, United States of America; Santa Clara, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720740637
- RF/Analog Design/Mixed-Signal Engineering Internship – Summer 2027 · San Diego, California, United States of America; Tempe, Arizona, United States of America; Irvine, California, United States of America; Santa Clara, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720740912
- Modular Engineering Internship – Summer 2027 · Los Altos, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446721246663
- Security (Product, Systems, Cyber) Engineering Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720740636

## Teradata
- College & Interns ·  ·  · 
- AI Studio Product Manager Intern ·  · 2026-12-01T22:41:08.74Z · 
- Product Manager Intern - Agentic Developer Platform ·  · 2026-12-01T22:40:13.623Z · 
- Software Engineer Intern — Agentic Database ·  · 2026-12-01T22:38:56.387Z · 
- AI Studio Product Manager Intern - 220858 · Full Time Hybrid San Diego, CA, USA Posted 1 day ago Apply Our Internship Program Our Internship Program Our summer internship program lasts 10-12 wee ·  · https://careers.teradata.com/jobs/220858/ai-studio-product-manager-intern?j_idx=14
- Product Manager Intern - Agentic Developer Platform - 220857 · Full Time Hybrid San Diego, CA, USA Posted 1 day ago Apply Our Internship Program Our Internship Program Our summer internship program lasts 10-12 wee ·  · https://careers.teradata.com/jobs/220857/product-manager-intern-agentic-developer-platform?j_idx=15
- Software Engineer Intern — Agentic Database - 220844 · Full Time Remote San Diego, CA, USA Posted 1 day ago Apply Our Internship Program Our Internship Program Our summer internship program lasts 10-12 wee ·  · https://careers.teradata.com/jobs/220844/software-engineer-intern-agentic-database?j_idx=16

## General Atomics
- Intern - Research & Development ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238167
- Intern - Accounting ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238363
- Intern - Nuclear Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234630
- Intern - Information Technology Systems ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234629
- Intern - Mechanical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234633
- Intern - Chemical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234634
- Intern - Aerospace/ Aeronautical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234632
- Intern - Electrical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234635
- Intern - Software/ Computer Engineering, Computer Science ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234636
- Intern - Manufacturing ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234641

## Viasat
- Antenna Engineer Intern · Duluth · 2026-12-02T18:19:00+0000 · https://careers.viasat.com/jobs/9950?lang=en-us
- Industrial Engineer Intern · Duluth · 2026-11-06T21:22:00+0000 · https://careers.viasat.com/jobs/6691?lang=en-us
- Industrial Engineer Intern · Tempe · 2026-11-06T21:22:00+0000 · https://careers.viasat.com/jobs/6691?lang=en-us
- Program Management Intern · Duluth · 2026-11-19T15:45:00+0000 · https://careers.viasat.com/jobs/8491?lang=en-us
- Early career internships ·  ·  · https://careers.viasat.com/internships
- Read More about Industrial Engineer Intern 6691 ·  ·  · https://careers.viasat.com/jobs/6691?lang=en-us
- Read More about Industrial Engineer Intern 6692 ·  ·  · https://careers.viasat.com/jobs/6692?lang=en-us
- Read More about Program Management Intern 8491 ·  ·  · https://careers.viasat.com/jobs/8491?lang=en-us
- Read More about Antenna Engineer Intern 9950 ·  ·  · https://careers.viasat.com/jobs/9950?lang=en-us
- Early careers internship ·  ·  · https://careers.viasat.com/internships

## Dexcom
- 2027 US Summer Internship - Early Interest · San Diego, California ·  · https://careers.dexcom.com/careers/job/40100410

## Experian
- Operations Assistant Internship · Mid Valley City, Lingkaran Syed Putra,, KUALA LUMPUR, Malaysia (remote) · 2026-11-25 · https://jobs.smartrecruiters.com/Experian/744000163630024
- Software Engineering Intern · Cyberjaya, Selangor, Malaysia · 2026-11-17 · https://jobs.smartrecruiters.com/Experian/744000161988609
- AI Developer Intern · Cyberjaya, Selangor, Malaysia · 2026-10-19 · https://jobs.smartrecruiters.com/Experian/744000156347739

## Petco
- Intern, Accounting – Inventory Accounting ·  ·  · https://careers.petco.com/job/san-antonio/intern-accounting-inventory-accounting/47428/101142235168
- Intern, Accounting – Accounts Payable ·  ·  · https://careers.petco.com/job/san-antonio/intern-accounting-accounts-payable/47428/101142234992

## Navy Federal
- Year-Round Interns ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#interns
- Summer Associate Internships ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#associates
- MADE Interns ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#partner_programs
- Summer Associate Internship (Internal Audit - IT Audit) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Internal Audit - Operational Audit) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Internal Communications Specialist) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst - Security Regulatory Compliance) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst - Security) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Legal) · Vienna, VA, United States · 2026-09-09 · 
- Intern - Year Round (Systems Support) · Pensacola, FL, United States · 2026-11-20 · 
- Summer Associate Internship (Consumer Lending Experience Management) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Product Security Engineer) · Vienna, VA, United States · 2026-09-09 · 
- Interns ·  ·  · 

## Clear Street
- Co-Op Program (Computer Science) · Umeå, Sweden · 2026-12-01 · https://job-boards.greenhouse.io/clearstreet/jobs/8256262

## Schwab
- Interns ·  ·  · https://www.schwabjobs.com/internship-academy
- 2027 Treasury Modeling Intern · Lone Tree, CO Requisition ID: 2026-126255 Application deadline: 2026-12-04 ·  · https://www.schwabjobs.com/job/lone-tree/2027-treasury-modeling-intern/33727/103752584240
- 2027 Marketing Intern (Austin Only) · Austin, TX Requisition ID: 2026-126261 Application deadline: 2026-12-06 ·  · https://www.schwabjobs.com/job/austin/2027-marketing-intern-austin-only/33727/100943331328
- 2027 SOX Compliance Intern · Lone Tree, CO Requisition ID: 2026-126253 Application deadline: 2026-12-04 ·  · https://www.schwabjobs.com/job/lone-tree/2027-sox-compliance-intern/33727/100959818672
- 2027 Model Risk Software Engineering Intern (Southlake Only) · Southlake, TX Requisition ID: 2026-126262 Application deadline: 2026-12-07 ·  · https://www.schwabjobs.com/job/southlake/2027-model-risk-software-engineering-intern-southlake-only/33727/101137965680
- Students · We’re all-in when it comes to developing talent – from internships and academies to our tech leader program. Learn more ·  · https://www.schwabjobs.com/internship-academy
