# Lookout scraper report

Run: 2026-12-16 21:52 PT (approx) · 28 ok · 4 failed · 106 postings

| Company | Method | Status | Postings | Detail / error | Secs |
|---|---|---|---|---|---|
| Kaiser Permanente | browser | ok | 14 | browser: http 200, 73 links, 3 json responses, title 'Search our Job Opportunities at Kaiser Permanente' | 10.5 |
| Intuit | browser | ok | 19 | browser: http 200, 112 links, 15 json responses, title 'Explore Careers at Intuit / Open Positions Available' | 25.0 |
| Qualcomm | browser (api fallback) | ok | 13 | eightfold api failed: HTTPError: 403 Client Error: FORBIDDEN for url: https://careers.qualcomm.com/api/apply/v2/jobs?domain=qualcomm.com&query=intern&start=0&num=100 | 9.2 |
| ResMed | workday | ok | 2 | api: 318 jobs checked | 3.9 |
| Shield AI | lever | ok | 0 | api: 0 jobs checked | 0.3 |
| ServiceNow | smartrecruiters | ok | 0 | api: 0 jobs checked | 0.3 |
| Teradata | browser | ok | 10 | browser: http 200, 203 links, 9 json responses, title 'Search Careers at Teradata' | 8.9 |
| General Atomics | browser | ok | 10 | browser: http 200, 52 links, 4 json responses, title 'Search Jobs at General Atomics and Affiliated Companies' | 8.4 |
| Viasat | browser | ok | 14 | browser: http 200, 69 links, 22 json responses, title 'Viasat Careers' | 10.2 |
| Drata | ashby | ok | 0 | api: 5 jobs checked | 0.1 |
| Cordial | greenhouse | ok | 0 | api: 9 jobs checked | 0.1 |
| ClickUp | ashby | ok | 0 | api: 44 jobs checked | 0.1 |
| Scripps Health | browser | ok | 0 | browser: http 200, 58 links, 4 json responses, title 'Scripps Health Careers – Job Search Results' | 9.8 |
| Illumina | browser (api fallback) | ok | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://illumina.wd1.myworkdayjobs.com/wday/cxs/illumina/illumina-universityrecruiting/jobs | 11.2 |
| Turquoise Health | browser (api fallback) | ok | 0 | ashby api failed: HTTPError: 404 Client Error: Not Found for url: https://api.ashbyhq.com/posting-api/job-board/turquoisehealth | 20.8 |
| Cortica | greenhouse | ok | 0 | api: 50 jobs checked | 0.1 |
| Aya Healthcare | browser | failed | 0 | browser: blocked or error page (http 403, 2 links, 0 json responses, title 'Just a moment...') | 7.6 |
| Dexcom | browser (api fallback) | ok | 1 | eightfold api failed: HTTPError: 403 Client Error: FORBIDDEN for url: https://careers.dexcom.com/api/apply/v2/jobs?domain=dexcom.com&query=intern&start=0&num=100 | 8.7 |
| LPL Financial | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://lplfinancial.wd1.myworkdayjobs.com/wday/cxs/lplfinancial/University/jobs / browser: blocked or e | 11.8 |
| Experian | smartrecruiters | ok | 3 | api: 65 jobs checked | 0.5 |
| Petco | browser | ok | 2 | browser: http 200, 49 links, 31 json responses, title 'Search our Job Opportunities at Petco' | 11.1 |
| SDCCU | browser | ok | 0 | browser: http 200, 239 links, 11 json responses, title 'Work for San Diego’s BEST Credit Union and BEST Place to Wor' | 15.2 |
| Navy Federal | browser | ok | 13 | browser: http 200, 109 links, 7 json responses, title 'Search Jobs - Navy Federal Credit Union Careers' | 10.0 |
| Axos | browser (api fallback) | failed | 0 | workday api failed: HTTPError: 429 Client Error: Too Many Requests for url: https://axos.wd5.myworkdayjobs.com/wday/cxs/axos/Axos/jobs / browser: blocked or error page (http 429, 0 | 11.4 |
| Trust+Will | greenhouse | ok | 0 | api: 2 jobs checked | 0.1 |
| Clear Street | greenhouse | ok | 0 | api: 31 jobs checked | 0.1 |
| Schwab | browser | ok | 4 | browser: http 200, 62 links, 4 json responses, title 'Search our Job Opportunities at Charles Schwab' | 11.6 |
| In-N-Out | browser | failed | 0 | browser: page asks for a login (title: Login / In-N-Out) | 6.9 |
| Reef | browser | ok | 1 | browser: http 200, 3 links, 16 json responses, title 'Career Center / Recruitment' | 8.5 |
| WD-40 | browser | ok | 0 | browser: http 200, 110 links, 4 json responses, title 'Current Opportunities - WD-40 Company' | 6.1 |
| Karl Strauss | browser | ok | 0 | browser: http 200, 12 links, 15 json responses, title 'Job Opportunities' | 9.0 |
| AleSmith | browser | ok | 0 | browser: http 200, 78 links, 8 json responses, title 'Career Opportunities / AleSmith Brewing Company' | 31.2 |

## Kaiser Permanente
- Internships ·  ·  · https://www.kaiserpermanentejobs.org/internships
- Pharmacy Intern · Manteca, CA, Onsite, Regular, Call-in/On-Call, Evening shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/manteca/pharmacy-intern/641/103892092992
- Pharmacy Intern · San Jose, CA, Onsite, Regular, Call-in/On-Call, Evening shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/san-jose/pharmacy-intern/641/103704297264
- Pharmacy Intern · Sacramento, CA, Onsite, Regular, Call-in/On-Call, Evening shift, 1 hours ·  · https://www.kaiserpermanentejobs.org/job/sacramento/pharmacy-intern/641/103576516784
- Consulting Master's Intern · Pleasanton, CA, Remote, Temporary, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pleasanton/consulting-master-s-intern/641/103448377008
- Consulting Bachelor's Intern · Pasadena, CA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pasadena/consulting-bachelor-s-intern/641/103232041456
- Consulting Master's Intern · Pasadena, CA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/pasadena/consulting-master-s-intern/641/103232041440
- Actuarial Services Bachelor's Intern · Renton, WA, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/renton/actuarial-services-bachelor-s-intern/641/104619641072
- Actuarial Services Bachelor's Intern · Hyattsville, MD, Flexible, Regular, Full-time, Day shift, 40 hours ·  · https://www.kaiserpermanentejobs.org/job/hyattsville/actuarial-services-bachelor-s-intern/641/104453358896
- Intern Pharmacist · Los Angeles, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/los-angeles/intern-pharmacist/641/98719524864
- Intern Pharmacist · Redlands, CA, Onsite, Regular, Part-time, Variable shift, 16 hours ·  · https://www.kaiserpermanentejobs.org/job/redlands/intern-pharmacist/641/104412537808
- Intern Pharmacist · Victorville, CA, Onsite, Regular, Part-time, Variable shift, 16 hours ·  · https://www.kaiserpermanentejobs.org/job/victorville/intern-pharmacist/641/104104299216
- Intern Pharmacist · Baldwin Park, CA, Onsite, Regular, Part-time, Variable shift, 24 hours ·  · https://www.kaiserpermanentejobs.org/job/baldwin-park/intern-pharmacist/641/104104298160
- Intern Pharmacist · Fontana, CA, Onsite, Regular, Part-time, Variable shift, 16 hours ·  · https://www.kaiserpermanentejobs.org/job/fontana/intern-pharmacist/641/104010787616

## Intuit
- Internships ·  ·  · https://www.intuit.com/careers/programs/internships/
- Summer 2027 Product Manager Intern · Multiple Locations Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-product-manager-intern/27595/100620927632
- Summer 2027: Product Design Intern · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-product-design-intern/27595/100620927648
- Summer 2027: Design Technologist Intern · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-design-technologist-intern/27595/104608918912
- Summer 2027: AI Science Intern · Multiple Locations Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-ai-science-intern/27595/100620927536
- Summer 2027: Cybersecurity Compliance Intern · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-cybersecurity-compliance-intern/27595/101955844192
- Summer 2027: MBA Strategic Finance Intern, GBSG · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-gbsg/27595/101319962576
- Summer 2027: Technical Compliance Manager Intern · San Diego, California Save ·  · https://jobs.intuit.com/job/san-diego/summer-2027-technical-compliance-manager-intern/27595/101632992496
- Summer 2027: PhD AI Research Intern · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-phd-ai-research-intern/27595/100620927776
- Summer 2027: MS Fraud & Risk Intern · Multiple Locations Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-ms-fraud-and-risk-intern/27595/100620927744
- Summer 2027: Technical Program Manager (TPM) Intern · Multiple Locations Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-technical-program-manager-tpm-intern/27595/100620927664
- Summer 2027: MBA Strategic Finance Intern, Consumer Group · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-consumer-group/27595/101319962560
- Summer 2027: Strategic MBA Finance Intern, Consumer Group · San Diego, California Save ·  · https://jobs.intuit.com/job/san-diego/summer-2027-strategic-mba-finance-intern-consumer-group/27595/101319962544
- Summer 2027: MBA Product Marketing Intern, Payments · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-product-marketing-intern-payments/27595/101313094448
- Summer 2027: MBA Strategic Finance Intern, Tech Eco · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-strategic-finance-intern-tech-eco/27595/101319962624
- Summer 2027: Software Engineering Intern - Cybersecurity · Mountain View, California Save ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-software-engineering-intern-cybersecurity/27595/100620927616
- Summer 2027: Design Technologist Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-design-technologist-intern/27595/104608918912
- Summer 2027: MBA Marketing Intern, Out-Market Investment Diagnostic (NTTF) · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-mba-marketing-intern-out-market-investment-diagnostic-nttf/27595/101999313376
- Summer 2027: Cybersecurity Compliance Intern · Mountain View, California ·  · https://jobs.intuit.com/job/mountain-view/summer-2027-cybersecurity-compliance-intern/27595/101955844192

## Qualcomm
- Sales & Business Development Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446721346084
- Finance & Accounting Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446721159170
- Security (Product, Systems, Cyber) Engineering Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720740636
- Enterprise & Data Center AI Business Development Intern · Mexico City, Distrito Federal, Mexico ·  · https://careers.qualcomm.com/careers/job/446722504016
- Edge AI Business Development Intern · Mexico City, Distrito Federal, Mexico ·  · https://careers.qualcomm.com/careers/job/446722503728
- AI & Datacenter Business Development Intern (São Paulo) · Sao Paulo, São Paulo, Brazil ·  · https://careers.qualcomm.com/careers/job/446722651301
- FY27 Intern - PAL Firmware Development Internship - Canada (16 months) · Markham, Ontario, Canada ·  · https://careers.qualcomm.com/careers/job/446721229661
- Product Management Internship - Summer 2027 · San Diego, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720741706
- Machine Learning & Artificial Intelligence Engineering Internship – Summer 2027 · San Diego, California, United States of America; Austin, Texas, United States of America; Boxborough, Massachusetts, United States of America; New Jersey, United States of America; New York City, New  ·  · https://careers.qualcomm.com/careers/job/446720740525
- FY27 Intern - Business Development/Sales intern - Colombia Remote · Colombia - Remote, Colombia; Remote ·  · https://careers.qualcomm.com/careers/job/446719378698
- Multimedia Engineering Internship – Summer 2027 · San Diego, California, United States of America; Santa Clara, California, United States of America ·  · https://careers.qualcomm.com/careers/job/446720740640
- Qualcomm Government Technologies (QGOV) Engineering Internship – Summer 2027 (San Diego or Boulder) | US CITIZENSHIP REQUIRED · San Diego, California, United States of America ·  · 
- Hardware (CPU, GPU, SoC, Digital Design, DV) Engineering Internship – Summer 2027 · San Diego, California, United States of America; Austin, Texas, United States of America; Boxborough, Massachusetts, United States of America; Tempe, Arizona, United States of America; Santa Clara, Ca ·  · https://careers.qualcomm.com/careers/job/446720740649

## ResMed
- Intern, Manufacturing Digital Transformation · Singapore, Singapore · Posted 5 Days Ago · https://resmed.wd3.myworkdayjobs.com/ResMed_External_Careers/job/Singapore-Singapore/Intern--Manufacturing-Digital-Transformation_JR_054270-1
- Technical Service & Support Intern LATAM · Brooklin, Sao Paulo, BR · Posted 30+ Days Ago · https://resmed.wd3.myworkdayjobs.com/ResMed_External_Careers/job/Brooklin-Sao-Paulo-BR/Technical-Service---Support-Intern-LATAM_JR_047268-1

## Teradata
- College & Interns ·  ·  · 
- Agentic AI Intern ·  · 2026-12-16T00:33:20.07Z · 
- CAO Innovation and Automation Intern ·  · 2026-12-07T05:02:12.647Z · 
- HR Innovation and Automation Intern ·  · 2026-12-03T17:16:44.883Z · 
- Legal Innovation and Automation Intern ·  · 2026-12-03T17:14:14.96Z · 
- Agentic AI Intern - 220847 · Full Time Hybrid San Diego, CA, USA Posted 1 day ago Apply Our Internship Program Our Internship Program Our summer internship program lasts 10-12 wee ·  · https://careers.teradata.com/jobs/220847/agentic-ai-intern?j_idx=4
- CAO Innovation and Automation Intern - 220667 · Full Time Hybrid Pune, Maharashtra, India | Airoli, Navi Mumbai, Maharashtra 400708, India Posted 10 days ago Apply Our Company At Teradata, we believ ·  · https://careers.teradata.com/jobs/220667/cao-innovation-and-automation-intern?j_idx=31
- CAO Innovation and Automation Intern - 220668 · Full Time Hybrid Pune, Maharashtra, India | Airoli, Navi Mumbai, Maharashtra 400708, India Posted 10 days ago Apply Our Company At Teradata, we believ ·  · https://careers.teradata.com/jobs/220668/cao-innovation-and-automation-intern?j_idx=32
- HR Innovation and Automation Intern - 220670 · Part Time Hybrid San Diego, CA, USA Posted 13 days ago Apply Our company At Teradata, we believe that people thrive when empowered with better informa ·  · https://careers.teradata.com/jobs/220670/hr-innovation-and-automation-intern?j_idx=36
- Legal Innovation and Automation Intern - 220669 · Part Time Hybrid San Diego, CA, USA Posted 13 days ago Apply Our company At Teradata, we believe that people thrive when empowered with better informa ·  · https://careers.teradata.com/jobs/220669/legal-innovation-and-automation-intern?j_idx=37

## General Atomics
- Intern - Mechanical Engineer ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238021
- Intern - Energy Management ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238177
- Intern - Materials Modeling Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238297
- Intern - Research & Development ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238167
- Intern - Accounting ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5238363
- Intern - Nuclear Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234630
- Intern - Information Technology Systems ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234629
- Intern - Chemical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234634
- Intern - Aerospace/ Aeronautical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234632
- Intern - Electrical Engineering ·  ·  · https://sjobs.brassring.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25539&siteid=5310&PageType=JobDetails&jobid=5234635

## Viasat
- Mechanical Engineer Intern · Duluth · 2026-12-16T19:16:00+0000 · https://careers.viasat.com/jobs/14669?lang=en-us
- Industrial Engineer Intern · Duluth · 2026-11-06T21:22:00+0000 · https://careers.viasat.com/jobs/6691?lang=en-us
- Industrial Engineer Intern · Tempe · 2026-11-06T21:22:00+0000 · https://careers.viasat.com/jobs/6691?lang=en-us
- Program Management Intern · Duluth · 2026-11-19T15:45:00+0000 · https://careers.viasat.com/jobs/8491?lang=en-us
- Cybersecurity Software Engineer Intern · Carlsbad · 2026-12-14T16:49:00+0000 · https://careers.viasat.com/jobs/14009?lang=en-us
- System Test Automation Engineer Intern · Germantown · 2026-12-10T17:37:00+0000 · https://careers.viasat.com/jobs/11933?lang=en-us
- Early career internships ·  ·  · https://careers.viasat.com/internships
- Read More about Industrial Engineer Intern 6691 ·  ·  · https://careers.viasat.com/jobs/6691?lang=en-us
- Read More about Industrial Engineer Intern 6692 ·  ·  · https://careers.viasat.com/jobs/6692?lang=en-us
- Read More about Program Management Intern 8491 ·  ·  · https://careers.viasat.com/jobs/8491?lang=en-us
- Read More about Cybersecurity Software Engineer Intern 14009 ·  ·  · https://careers.viasat.com/jobs/14009?lang=en-us
- Read More about System Test Automation Engineer Intern 11933 ·  ·  · https://careers.viasat.com/jobs/11933?lang=en-us
- Read More about Mechanical Engineer Intern 14669 ·  ·  · https://careers.viasat.com/jobs/14669?lang=en-us
- Early careers internship ·  ·  · https://careers.viasat.com/internships

## Dexcom
- 2027 US Summer Internship - Early Interest · San Diego, California ·  · https://careers.dexcom.com/careers/job/40100410

## Experian
- Operations Assistant Internship · Mid Valley City, Lingkaran Syed Putra,, KUALA LUMPUR, Malaysia (remote) · 2026-11-25 · https://jobs.smartrecruiters.com/Experian/744000163630024
- Software Engineering Intern · Cyberjaya, Selangor, Malaysia · 2026-11-17 · https://jobs.smartrecruiters.com/Experian/744000161988609
- AI Developer Intern · Cyberjaya, Selangor, Malaysia · 2026-10-19 · https://jobs.smartrecruiters.com/Experian/744000156347739

## Petco
- Intern, Accounting – Accounts Payable ·  ·  · https://careers.petco.com/job/san-antonio/intern-accounting-accounts-payable/47428/101142234992
- Intern, Accounting – Inventory Accounting ·  ·  · https://careers.petco.com/job/san-antonio/intern-accounting-inventory-accounting/47428/101142235168

## Navy Federal
- Year-Round Interns ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#interns
- Summer Associate Internships ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#associates
- MADE Interns ·  ·  · https://jobs.navyfederal.org/hcmUI/CandidateExperience/en/sites/nfcu/pages/early-careers#partner_programs
- Summer Associate Internship (Internal Audit - Operational Audit) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Internal Communications Specialist) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst - Security Regulatory Compliance) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Technical Risk Analyst - Security) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Legal) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Consumer Lending Experience Management) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Product Security Engineer) · Vienna, VA, United States · 2026-09-09 · 
- Summer Associate Internship (Identity & Access Management) · Vienna, VA, United States · 2026-09-09 · 
- Interns ·  ·  · 

## Schwab
- Interns ·  ·  · https://www.schwabjobs.com/internship-academy
- 2027 Treasury Modeling Intern · Lone Tree, CO Requisition ID: 2026-126255 Application deadline: 2026-12-18 Save for Later ·  · https://www.schwabjobs.com/job/lone-tree/2027-treasury-modeling-intern/33727/103752584240
- 2027 Model Risk Software Engineering Intern (Southlake Only) · Southlake, TX Requisition ID: 2026-126262 Application deadline: 2026-12-21 Save for Later ·  · https://www.schwabjobs.com/job/southlake/2027-model-risk-software-engineering-intern-southlake-only/33727/101137965680
- Students · We’re all-in when it comes to developing talent – from internships and academies to our tech leader program. Learn more ·  · https://www.schwabjobs.com/internship-academy

## Reef
- Intern, Materials ·  ·  · 
