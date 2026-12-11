---
layout: page
permalink: /impact/
title: Impact
description: Selected impact case studies — how our research with new forms of urban big data shapes policy and practice.
nav: true
nav_order: 4
---

Urban analytics is an applied field that brings the newest developments in data science and AI into the traditional urban planning domain. My aim has always been to positively influence policy and practice in using new forms of urban big data and advanced quantitative methods to understand urban phenomena — and to use credible, persuasive evidence to improve the form and sustainability of the built environment.

<p style="font-size:0.9em;opacity:0.75;font-style:italic;margin-top:10px;">The content is under development and will be updated actively.</p>

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px;margin:22px 0 8px;">
  <a href="#heat" style="text-decoration:none;color:inherit;border:1px solid rgba(128,128,128,0.3);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;">
    <img src="{{ '/assets/img/impact/impact-heat.png' | relative_url }}" alt="Heat inequality in housing" style="width:100%;aspect-ratio:16/9;object-fit:cover;display:block;" loading="lazy">
    <span style="padding:12px 14px 14px;display:block;">
      <strong style="font-size:1.02em;">1 · Hot Homes — heat inequality in housing</strong><br>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;font-weight:600;background:rgba(224,49,49,0.14);color:#e03131;">TBIJ · Southwark</span>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;border:1px solid rgba(128,128,128,0.4);">2023–</span>
    </span>
  </a>
  <a href="#mobility" style="text-decoration:none;color:inherit;border:1px solid rgba(128,128,128,0.3);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;">
    <img src="{{ '/assets/img/impact/impact-mobility.png' | relative_url }}" alt="Mobile phone mobility data" style="width:100%;aspect-ratio:16/9;object-fit:cover;display:block;" loading="lazy">
    <span style="padding:12px 14px 14px;display:block;">
      <strong style="font-size:1.02em;">2 · Mobile phone mobility data</strong><br>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;font-weight:600;background:rgba(25,113,194,0.14);color:#1971c2;">Glasgow City Council &amp; City Region</span>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;border:1px solid rgba(128,128,128,0.4);">2020–</span>
    </span>
  </a>
  <a href="#charity" style="text-decoration:none;color:inherit;border:1px solid rgba(128,128,128,0.3);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;">
    <img src="{{ '/assets/img/impact/impact-charity.png' | relative_url }}" alt="Data science for the third sector" style="width:100%;aspect-ratio:16/9;object-fit:cover;display:block;" loading="lazy">
    <span style="padding:12px 14px 14px;display:block;">
      <strong style="font-size:1.02em;">3 · Data science for the third sector</strong><br>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;font-weight:600;background:rgba(47,158,68,0.16);color:#2f9e44;">Salvation Army · Sustrans</span>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;border:1px solid rgba(128,128,128,0.4);">2017–</span>
    </span>
  </a>
  <a href="#spopt" style="text-decoration:none;color:inherit;border:1px solid rgba(128,128,128,0.3);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;">
    <img src="{{ '/assets/img/impact/impact-spopt.png' | relative_url }}" alt="Open-source spatial optimisation in practice" style="width:100%;aspect-ratio:16/9;object-fit:cover;display:block;" loading="lazy">
    <span style="padding:12px 14px 14px;display:block;">
      <strong style="font-size:1.02em;">4 · Open-source spatial optimisation in practice</strong><br>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;font-weight:600;background:rgba(8,127,91,0.16);color:#087f5b;">PySAL/spopt · AGILE · UCL</span>
      <span style="display:inline-block;margin-top:8px;padding:2px 10px;border-radius:1rem;font-size:0.78em;border:1px solid rgba(128,128,128,0.4);">2021–</span>
    </span>
  </a>
</div>

<h2 id="heat" style="margin-top:2.2rem;scroll-margin-top:90px;">1 · Hot Homes — heat inequality and sensor-enhanced housing surveys (Southwark, London)</h2>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(224,49,49,0.14);color:#e03131;">Partners: the Bureau of Investigative Journalism &amp; Impact on Urban Health</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2023–</span>
</p>

In **[Hot Homes](https://lambethclimatepartnership.org/case-study/hot-homes)** (August–September 2023), the Bureau of Investigative Journalism, Impact on Urban Health and our UBDC team fitted sensors in 40 South London homes, recording temperature, humidity and air quality every minute, alongside qualitative accounts of residents' health and wellbeing — developing and field-testing our **sensor-enhanced housing survey** methodology for monitoring indoor heat.

Headline findings:

- Despite a relatively mild summer, **every monitored home** exceeded the WHO-recommended 25°C indoor maximum for London — one stayed above it for over three weeks, including at night
- Some homes were **10°C hotter inside than outside** overnight
- During the one hot week, **80% of participants** said the heat at home was affecting their physical and mental health

{% assign hh_consult = "https://moderngov.southwark.gov.uk/documents/s118394/Appendix%203%20Climate%20Resilience%20and%20Adaptation%20Strategy%20-%20Consultation%20Report.pdf" %}{% assign hh_actions = "https://moderngov.southwark.gov.uk/documents/s118393/Appendix%202%20Climate%20Resilience%20and%20Adaptation%20Strategy%20-%20Action%20Points.pdf" %}{% assign hh_press = "https://web.archive.org/web/20240301090208/https://www.southwark.gov.uk/news/2024/feb/1-million-of-funding-to-combat-flooding-and-overheating-in-southwark" %}{% assign hh_annual = "https://www.southwark.gov.uk/sites/default/files/2024-12/LBS%20-%20Climate%20change%20annual%20report%202024%20v4_accessible.pdf" %}{% assign hh_annual_cab = "https://moderngov.southwark.gov.uk/documents/s122265/Appendix%201%20Climate%20Change%20Annual%20Report%202024.pdf" %}{% assign hh_jsna = "https://www.southwark.gov.uk/sites/default/files/2025-07/Hot-weather-and-health.pdf" %}{% assign hh_esc = "https://moderngov.southwark.gov.uk/documents/s136437/Climate%20Adaptation%20-%20Appendices%201%202%20and%203.pdf" %}
**From data to policy — what Southwark Council's own documents say:**

Each step below rests on a document that names the study, quoted verbatim; page numbers link to the page of the PDF.

1. **December 2023 · the council on the findings.** In the Bureau's [report of the results](https://www.thebureauinvestigates.com/stories/2023-12-05/revealed-escalating-effects-of-hot-summers-on-uk-housing), Southwark's cabinet member for the climate emergency, clean air and streets, Cllr James McAsh, said: *"We also recently held a consultation, which will be strengthened by the Hot Homes study, to help deepen our understanding of the issue of overheating within homes in the borough."*
2. **February 2024 · the consultation report names the study.** The monitoring overlapped with the public consultation on Southwark's draft Climate Resilience and Adaptation Strategy (29 August – 9 October 2023). The [Consultation Report]({{ hh_consult }}) that went to Cabinet on 6 February 2024 has a section headed "Hot homes study" ([p. 19]({{ hh_consult }}#page=19)): *"From early August to mid-September this year, 40 properties in Southwark were part of a study led by the Bureau of Investigative Journalism and University of Glasgow’s Urban Big Data Centre."* It adds that *"The council has been working with the researchers to be able to consider as much of the data as possible"*, and that officers met study participants on 13 September 2023 and *"heard first-hand about some of the experiences"*
3. **February 2024 · new action points.** The same report gives the council's response on overheating ([p. 20]({{ hh_consult }}#page=20)): *"Officers have added new and updated overheating action points for the strategy to tackle hot homes…"* Cabinet adopted the strategy that day and asked officers to deliver its action plan, which includes **Action A7** — *"Develop an approach to tackling 'hot homes' so residents who are most vulnerable to this issue have cooler homes."* ([Action Points]({{ hh_actions }}), p. 1)
4. **February 2024 · council press release.** Announcing the adopted strategy and £1 million for projects *"to help address things such as flooding and overheating"*, the council wrote: *"A detailed action plan has been produced with a number of actions that build on resident feedback – such as developing an approach to address ‘hot homes’ in the borough. Something also highlighted by engagement with the Bureau of Investigative Journalism, whose landmark study revealed the escalating effects of summers on UK housing."* ([press release, 6 February 2024]({{ hh_press }}) — archived copy; the words "landmark study…" link to the Bureau's report of the Hot Homes findings)
5. **September 2024 · Climate Change Annual Report.** The council's [annual climate report]({{ hh_annual }}) repeats the attribution ([p. 15]({{ hh_annual }}#page=15)): the action plan *"builds on resident feedback, such as developing an approach to address ‘hot homes’ in the borough, something highlighted by the Bureau of Investigative Journalism, whose landmark study revealed the effects of hotter summers on UK housing."*
6. **May 2025 · public health evidence base.** Southwark Public Health's [Hot Weather &amp; Health JSNA]({{ hh_jsna }}) lists *"The Bureau of Investigative Journalism &amp; University of Glasgow. Hot Homes project"* in its references (no. 27, [p. 75]({{ hh_jsna }}#page=75)) and names the project among those that *"have fed into this report"* ([p. 57]({{ hh_jsna }}#page=57)). It draws on the findings for housing — *"1 in 8 of the temperature monitoring research participants had to seek medical care as a direct result of their hot home"* ([p. 32]({{ hh_jsna }}#page=32)); infants — *"all participating Southwark households with a baby had indoor temperatures in excess of the threshold recommended to prevent sudden infant death"* ([p. 34]({{ hh_jsna }}#page=34)); communal heating — *"people living in social housing with a communal heating system experienced temperatures 1°C hotter than the average"* ([p. 34]({{ hh_jsna }}#page=34)); and cool spaces — *"25% of participants in the research project reported having ‘nowhere to go’ to get respite from heat"* ([p. 53]({{ hh_jsna }}#page=53))
7. **October 2026 · scrutiny briefing.** Three years on, the council's climate adaptation briefing to the Environment Scrutiny Commission (14 October 2026) summarises the JSNA ([appendices]({{ hh_esc }}), [p. 10]({{ hh_esc }}#page=10)): *"Temperature monitoring in a sample of 38 Southwark homes found every one exceeded 25°C … and separate research by the Bureau of Investigative Journalism found that one in eight participating households needed medical care as a direct result of a hot home."* (The JSNA identifies the 38-home monitoring as the Hot Homes project itself — [p. 57]({{ hh_jsna }}#page=57).)

<div style="border-left:3px solid var(--global-theme-color, #b509ac);background:rgba(128,128,128,0.08);padding:12px 16px;border-radius:0 8px 8px 0;margin:14px 0;">
  <strong>📄 Policy documents that name the study</strong>
  <ul style="margin:8px 0 2px;">
    <li><a href="{{ hh_consult }}#page=19">Climate Resilience and Adaptation Strategy — Consultation Report</a> — Southwark Cabinet, 6 February 2024 (Appendix 3), p. 19 — names the Bureau of Investigative Journalism and the University of Glasgow's Urban Big Data Centre</li>
    <li><a href="{{ hh_press }}">£1 million of funding to combat flooding and overheating in Southwark</a> — Southwark Council press release, 6 February 2024 (archived copy) — names the Bureau of Investigative Journalism</li>
    <li><a href="{{ hh_annual }}#page=15">Climate Change Annual Report 2024</a> — Southwark Council, September 2024, p. 15 (<a href="{{ hh_annual_cab }}#page=15">Cabinet version</a>, 16 September 2024) — names the Bureau of Investigative Journalism</li>
    <li><a href="{{ hh_jsna }}#page=75">Hot Weather &amp; Health: Southwark's Joint Strategic Needs Assessment</a> — Southwark Public Health, May 2025; reference 27 (p. 75) and pp. 29, 32–34, 53, 57 — names the Bureau of Investigative Journalism and the University of Glasgow</li>
    <li><a href="{{ hh_esc }}#page=10">Climate adaptation and resilience update — appendices</a> — Environment Scrutiny Commission, 14 October 2026, p. 10 — names the Bureau of Investigative Journalism</li>
  </ul>
</div>

{% assign hh_tracker = "https://moderngov.southwark.gov.uk/documents/s122266/Appendix%202%20Climate%20Change%20Action%20Plan%20Tracker.pdf" %}{% assign hh_jhws = "https://moderngov.southwark.gov.uk/documents/s125567/Appendix%201%20-%20Southwark%20Joint%20Health%20and%20Wellbeing%20Strategy%20-%20Draft%20Action%20Plan%202025-27.pdf" %}{% assign hh_cap = "https://moderngov.southwark.gov.uk/documents/s128754/Appendix%203%20Climate%20Action%20Plan.pdf" %}{% assign hh_hra = "https://moderngov.southwark.gov.uk/documents/b50018425/Supplemental%20Agenda%20No.%201%20Tuesday%2006-Jan-2026%2011.00%20Cabinet.pdf?T=9" %}{% assign hh_annual26 = "https://www.southwark.gov.uk/sites/default/files/2026-10/LBS%20-%20Climate%20change%20annual%20report%202026.pdf" %}{% assign hh_escrep = "https://moderngov.southwark.gov.uk/documents/s136436/Council%20climate%20adaptation%20and%20resilience.pdf" %}{% assign hh_chis = "https://moderngov.southwark.gov.uk/documents/s137413/Appendix%20-%20Council%20Homes%20Investment%20Strategy.pdf" %}
**What the council did next — from Action A7 to a Hot Homes programme:**

These later documents use the council's own name for the work, "hot homes", and do not cite the study again — the link back to it is steps 2–5 above, where the council's own papers connect the "hot homes" action to the study.

- **September 2024 · first year.** The [action plan tracker]({{ hh_tracker }}) reported to Cabinet records, against Action A7 (now coded 1A07): *"Held initial meetings exploring a collaborative multi-council team approach to Hot Homes"*, with the next milestone to *"Scope projects for a multi team approach to tackling hot homes for the most vulnerable."* ([p. 19]({{ hh_tracker }}#page=19))
- **March 2025 · health and wellbeing strategy.** The [Joint Health and Wellbeing Strategy action plan]({{ hh_jhws }}) for 2025–27, approved by the Health and Wellbeing Board on 13 March 2025, includes Action 4.13 — *"Develop a cross-Council action plan to limit the impacts of hot weather on health"* — with a commitment to *"Pilot initiatives to better understand and address ‘hot homes’"* by March 2027 ([p. 49]({{ hh_jhws }}#page=49))
- **September 2025 · Climate Action Plan.** Cabinet merged the adaptation strategy into a single Climate Change Strategy on 16 September 2025. Under Action 1 of the new [Climate Action Plan]({{ hh_cap }}) — on making council homes resilient to climate change, led by the Asset Management and Southwark Construction teams — the council will *"Implement a portfolio of measures to support residents who are most vulnerable to overheating in their homes, improve thermal comfort and reduced heat risk on very hot days."* ([p. 8]({{ hh_cap }}#page=8)) Action 24 adds a programme with the NHS and voluntary sector *"based on recommendations in our Hot Weather and Health Joint Strategic Needs Assessment (JSNA)"* ([p. 35]({{ hh_cap }}#page=35)) — the assessment that draws on the study (step 6)
- **January 2026 · housing budget.** Cabinet's Housing Revenue Account rent and charges report for 2026–27 (final version, 6 January 2026) lists the measure in its decarbonisation and climate adaptation programme for council housing, now naming a programme: *"Implement a portfolio of measures to support residents most vulnerable to overheating in their homes, including through the hot homes programme."* ([p. 13]({{ hh_hra }}#page=13))
- **October 2026 · analysis complete, pilot scheduled.** Under the heading "Hot homes", the [Climate Change Annual Report 2026]({{ hh_annual26 }}) states: *"We have completed a detailed analysis of overheating risk across our housing stock and an appraisal of passive cooling measures to inform the development a ‘Hot Homes’ programme and future investment decisions."* ([p. 10]({{ hh_annual26 }}#page=10)) The briefing to the Environment Scrutiny Commission on 14 October 2026 — the one whose appendices cite the study (step 7) — reports that the council's *"emerging Hot Homes pilot has completed its developmental work"*, with estates shortlisted using GLA and Arup heat vulnerability data, and *"is scheduled for implementation from summer 2027"* ([p. 11]({{ hh_escrep }}#page=11))
- **December 2026 · Council Homes Investment Strategy.** The annual report adds that the Hot Homes work *"will also help shape the new Council Homes Investment Strategy"*. That [strategy]({{ hh_chis }}), published for approval by the council's Executive on 17 December 2026, has a section on climate adaptation and heat resilience in homes: in its first two years the council will assess overheating risk across its housing, including *"monitoring conditions in a representative sample of properties and evaluating practical interventions"*, with potential measures to follow *"a passive-first approach"* — external shading, solar-control glazing or film, better ventilation, ceiling fans. It is explicit that it *"does not currently include a fully designed or funded programme of improvements within homes"*; this first phase is to prepare *"a targeted climate-resilience programme for separate approval"* ([pp. 61–62]({{ hh_chis }}#page=61))

In short: by December 2026 the action point had become a named programme in development — a stock-wide overheating analysis completed, estates shortlisted and a pilot scheduled for summer 2027 — while a funded programme of works inside homes still awaits separate approval.

**Cited beyond Southwark:**

- **Lambeth Council and Impact on Urban Health** — the *[Cooling Fiveways](https://lambethclimatepartnership.org/case-study/cooling-fiveways)* heat-risk research project (June–October 2025) reports that 70% of its survey respondents were experiencing uncomfortable levels of heat at home — figures *"consistent with work published by the Resolution Foundation and conducted in Southwark by the Bureau of Investigative Journalism, sponsored by Impact on Urban Health"*
- **Lambeth Climate Partnership** — features [Hot Homes](https://lambethclimatepartnership.org/case-study/hot-homes) as a climate adaptation case study credited to *"The Bureau of Investigative Journalism / Impact on Urban Health / University of Glasgow"*, noting that the sensors *"were sent to the University of Glasgow’s Urban Big Data Centre for analysis"*

**Research outputs:**

- Peer-reviewed analysis of the 2023 sensor data with University of Cambridge collaborators — *[Heat stress dichotomy: long-term adaptation and acute shock in London domestic environments](https://doi.org/10.1098/rsta.2024.0567)* (Philosophical Transactions of the Royal Society A, 2025; [University news](https://www.gla.ac.uk/news/headline_1224837_en.html)) — found that 26 of 39 homes experienced at least one indoor "mini-heatwave" in a summer with only two official heatwaves outdoors, and that homes with better EPC ratings overheated more often
- Research building on this work — *Hidden Vulnerability and Heat-Triggered Decompensation: Rethinking Urban Overheating Beyond Clinical Risk*, led by lab PDRA [Dr Mingyu Zhu]({{ '/people/#mingyu-zhu' | relative_url }}) — won the **[Design research for healthy cities award](https://www.healthycitydesign.global/news-media/hcd2026-awards-winners-revealed)** at the Healthy City Design 2026 International Congress

Media and data: TBIJ ([Jun 2023](https://www.thebureauinvestigates.com/blog/2023-06-30/the-rising-danger-of-hot-summers/), [Sep 2023](https://www.thebureauinvestigates.com/stories/2023-09-11/no-escape-communal-heating-makes-homes-unbearable-during-heatwave/), [Dec 2023](https://www.thebureauinvestigates.com/stories/2023-12-05/revealed-escalating-effects-of-hot-summers-on-uk-housing), [resident stories](https://www.thebureauinvestigates.com/stories/2023-12-05/stifling-suffocating-unliveable-life-in-a-overheating-home)), [the Mirror](https://www.mirror.co.uk/news/uk-news/uks-overheating-summer-health-crisis-31597681), [Naked Politics](https://www.nakedpolitics.co.uk/too-hot-to-rent-the-housing-crisis-britain-isnt-ready-for/) (September 2026), project funder [Impact on Urban Health](https://urbanhealth.org.uk/insights/news/overheating-homes-climate-health-crisis), [University of Glasgow news](https://www.gla.ac.uk/news/headline_1026834_en.html), UBDC's [impact story](https://www.ubdc.ac.uk/impact-story/ps1m-investment-pledged-in-response-to-hot-homes-project), and an [open dataset](https://github.com/qszhao/SensorEnhancedSurveyHeatInvestigation) released via [UBDC](https://www.ubdc.ac.uk/news/ubdc-data-analysis-reveals-concern-for-the-uks-overheating-homes) — extended in June 2026 with a [supplementary release](https://doi.org/10.5281/zenodo.20709091) of building age and insulation data.

<h2 id="mobility" style="margin-top:2.4rem;scroll-margin-top:90px;">2 · Mobile phone app data for understanding travel behaviour — Glasgow City Council &amp; Glasgow City Region</h2>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(25,113,194,0.14);color:#1971c2;">Partners: Glasgow City Council (GCC) &amp; Glasgow City Region (GCR)</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2020–</span>
</p>

As project co-lead of UBDC's mobile phone data research group, I helped turn two major mobile phone app datasets (Huq and Tamoco) into policy-ready mobility products — origin–destination (OD) matrices, home location estimation, and site visitation patterns — delivered to GCC and GCR for transport planning, greenspace management, and post-pandemic economic recovery, when traditional surveys were too slow to capture changing behaviour ([methodology paper](https://doi.org/10.1016/j.apgeog.2023.102997)).

Where the products have been used:

- **Strategic Parking Plan** — Atkins used the OD matrices to model travel and parking demand, feeding into the Glasgow Transport Strategy Spatial Delivery Framework
- **Clyde Mission** — GCR analysed pre-/during-pandemic commuting to the Clyde River corridor
- **Open space use** — visitation patterns for 51 open spaces; in-depth analyses of Kelvingrove Park and Glasgow Green (visitor volumes, local vs non-local, daily profiles) supporting Parks Management budgeting and the Open Space Strategy
- **Transport strategy appraisal** — Jacobs/Steer combined the OD matrices with Census travel-to-work data to appraise interventions such as public transport corridors
- **Strategic Bus Network Plan** — Jacobs used the OD matrices to help design the bus network Glasgow needs
- **City Network modelling** — AECOM is using the OD matrices for full-city traffic modelling for the Liveable Neighbourhoods programme, with outputs owned by GCC for reuse
- **City of Edinburgh Council** — as long-standing council collaborators moved on to Edinburgh, mobility data products have now been shared with the City of Edinburgh Council to explore similar applications (2026, ongoing)

<div style="border-left:3px solid var(--global-theme-color, #b509ac);background:rgba(128,128,128,0.08);padding:12px 16px;border-radius:0 8px 8px 0;margin:14px 0;">
  <strong>📄 Policy documents</strong>
  <ul style="margin:8px 0 2px;">
    <li><a href="https://www.glasgow.gov.uk/transportstrategy">Glasgow Transport Strategy — Spatial Delivery Framework</a> — approved by the council's City Administration Committee, 8 February 2024 (<a href="https://www.glasgow.gov.uk/media/7007/GTS-Spatial-Delivery-Framework-February-2024/pdf/Glasgow_Transport_Strategy_Spatial_Delivery_Framework_-_Feburary_2024_Accessible_version.pdf">PDF</a>)</li>
    <li><a href="https://www.glasgow.gov.uk/openspacestrategy">Glasgow Open Space Strategy</a> — visitation evidence supporting the strategy's next steps and future evidence-based policies</li>
  </ul>
</div>

Project pages and open data: the UBDC project [Understanding the use of urban greenspaces with big data](https://www.ubdc.ac.uk/research-theme/environment-health/understanding-use-of-urban-greenspaces-with-big-data) (in partnership with Glasgow City Council; ESRC grant [ES/W012979/1](https://gtr.ukri.org/projects?ref=ES%2FW012979%2F1)), the open [Mobility Metrics for Glasgow City Region](https://researchdata.gla.ac.uk/1892/) and [Huq packaged data 2019–2024](https://researchdata.gla.ac.uk/1911/) datasets, the UBDC [transport and mobility data catalogue](https://www.ubdc.ac.uk/data-theme/transport-and-mobility), and joint outputs with GCC on greenspace visitation ([GIScience 2021](https://doi.org/10.25436/E2D59P); [GIScience 2023 poster](https://eprints.gla.ac.uk/305577/) — *"A Collaboration with Glasgow City Council to Aid in Open Space Policy and Operations"*). This work was underpinned by the Urban Big Data Centre's ESRC data service grants ([ES/L011921/1](https://gtr.ukri.org/projects?ref=ES%2FL011921%2F1); [ES/S007105/1](https://gtr.ukri.org/projects?ref=ES%2FS007105%2F1)).

In this work I deliberately enabled early-career colleagues to lead the partner relationships: PDRA Dr Michael Sinclair is now a permanent Lecturer in Urban Analytics at Glasgow, and PDRA Dr Saeed Maadi moved to a data science leadership role in local government.

<h2 id="charity" style="margin-top:2.4rem;scroll-margin-top:90px;">3 · Data science with charities and the third sector — the Salvation Army &amp; Sustrans</h2>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(47,158,68,0.16);color:#2f9e44;">Partners: the Salvation Army &amp; Sustrans</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2017–</span>
</p>

**The Salvation Army (2017–).** In my postdoctoral research in Arizona I optimised the Salvation Army Metro Phoenix utility assistance programme's in-person interview allocation; the results were implemented in their Phoenix office and published in [Applied Geography](https://doi.org/10.1016/j.apgeog.2020.102241). At Glasgow I brought the model to the Salvation Army UK: we co-designed an SGSSS collaborative PhD studentship (won in 2021, PhD student [Mohd Sarim]({{ '/people/#mohd-sarim' | relative_url }})) analysing internal data from their Employment Plus and community services to improve service efficiency — with a longer-term aim of extending data-driven decision-making across the Salvation Army's international branches and improving their data collection strategies.

**Sustrans (2021–).** Through an MSc collaborative dissertation (2021) and an MSc group project (2022) on primary and secondary school street interventions, our analyses were incorporated into Sustrans' work — including the active travel dashboard showing how pupils travel to school. Sustrans provided a paid internship for the dissertation student, and one of our 2022–23 MSc Urban Analytics graduates now holds a permanent position there.

<div style="border-left:3px solid var(--global-theme-color, #b509ac);background:rgba(128,128,128,0.08);padding:12px 16px;border-radius:0 8px 8px 0;margin:14px 0;">
  <strong>📄 Policy &amp; practice outputs</strong>
  <ul style="margin:8px 0 2px;">
    <li>Interview-allocation strategy implemented in the Salvation Army Metro Phoenix utility assistance programme (<a href="https://doi.org/10.1016/j.apgeog.2020.102241">Applied Geography, 2020</a>)</li>
    <li>Analytical results informing internal service decisions in the Salvation Army UK's Employment Plus programme</li>
    <li>School travel analyses incorporated into Sustrans' active travel dashboard for Scottish school streets</li>
  </ul>
</div>

<h2 id="spopt" style="margin-top:2.4rem;scroll-margin-top:90px;">4 · Open-source spatial optimisation in practice — from spopt to UCL student placements</h2>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(8,127,91,0.16);color:#087f5b;">Partners: PySAL &amp; AGILE &amp; UCL</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2021–</span>
</p>

Through [PySAL/spopt](https://github.com/pysal/spopt) I contribute to and mentor open-source facility-location modelling — including four [Google Summer of Code projects]({{ '/opensource/' | relative_url }}) (2021–2025) and the **AGILE funding initiative** project *[Development of the spopt location modelling package to include the capacitated p-median problem](https://agile-gi.eu/activities/initiatives/development-of-open-source-python-modelling-package)* (2023, PI; [final report](https://agile-gi.eu/images/initiatives/documents/Funding_initiative_spopt_finalreport.pdf), [demo video](https://www.youtube.com/watch?v=u9EOdfe82Gs), [workshop materials](https://github.com/ljwolf/intro-to-spatialopt)).

The capacitated location-allocation methods were then applied to a real operational problem: **matching UCL trainee teachers to school placements across London** while respecting school capacities and minimising public-transport journey times ([GISRUK 2025 update](https://doi.org/10.5281/zenodo.15231178) — Bearman, Gaboardi, Roddy, Zhao, Chen &amp; Wolf).

Impact so far (reported by our UCL collaborators, July 2026):

- UCL has built the method into an internal tool — **APA (Automated Placement Allocation)** — now under user testing by the UCL Institute of Education
- Primary placements that previously took **over a week** of manual work are now allocated in **about 25 minutes**
- Around **60% of trainee teachers receive better journeys** and a further 20% equivalent journeys, compared with manual allocation
- UCL plans to extend the tool to **Pharmacy placements** next, and other universities running educational placements have expressed interest in adopting it

<div style="border-left:3px solid var(--global-theme-color, #b509ac);background:rgba(128,128,128,0.08);padding:12px 16px;border-radius:0 8px 8px 0;margin:14px 0;">
  <strong>📄 Practice outputs</strong>
  <ul style="margin:8px 0 2px;">
    <li><a href="https://github.com/pysal/spopt">PySAL/spopt</a> — open-source spatial optimisation package (capacitated p-median added through the AGILE initiative)</li>
    <li>APA (Automated Placement Allocation) — UCL's internal placement tool built on this location-allocation work, in testing with the UCL Institute of Education</li>
    <li><a href="https://agile-gi.eu/images/initiatives/documents/Funding_initiative_spopt_finalreport.pdf">AGILE funding initiative final report (PDF)</a> and <a href="https://doi.org/10.5281/zenodo.15231178">GISRUK 2025 paper</a></li>
  </ul>
</div>

<h2 style="margin-top:2.4rem;">Emerging impact</h2>

<h3 style="margin-top:1.4rem;">Port digital twin — Peel Ports (Clydeport)</h3>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(11,114,133,0.14);color:#0b7285;">Partners: Peel Ports Group (Clydeport) · Glasgow City Region</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2025–</span>
</p>

Dr Mingyu Zhu and I run a series of University of Glasgow projects building a digital twin of the Clyde port in collaboration with Peel Ports (Clydeport) and Glasgow City Region. The first two — **Digital Twin for Clyde Port — Building Collaborative Foundations for Sustainable Transitions** (ESRC Impact Acceleration Account, 2025–2026) and **Just Transitions in Waterfront — Scaling Up Business User Engagement in Port-City Digital Twin** (University of Glasgow Creative and Social Futures Fund, 2026) — laid the foundations: the IAA project established the collaboration and data sharing between the University, Clydeport and Glasgow City Region, and produced a first digital twin demonstrator of the container terminal at Greenock, which the three partners reviewed together in September 2026. The collaboration also brings Peel Ports data into the lab's research data sources.

**New for 2026–27 — from demonstrator to decision support.** A follow-on ESRC IAA award, **From Demonstrator to Decision Support: Operationalising the Clyde Port Digital Twin** (2026–2027; led by Dr Mingyu Zhu, with me as Co-I), moves the demonstrator towards a practical decision-support tool. Working with Clydeport's operational staff on a use case defined by the port — how container-yard equipment is deployed under different throughput scenarios — the project tests whether digital twin evidence can inform real operational and investment decisions, while Glasgow City Region brings the wider perspective on hinterland connectivity and development along the Clyde corridor. It will conclude with a preferred route to sustained adoption — for example a transferable licensed or commissioned service, or a partner-embedded model such as a Knowledge Transfer Partnership — and a costed implementation plan. *(Case study in development.)*

<h3 style="margin-top:1.6rem;">Glasgow waterfront regeneration — Glasgow Waters</h3>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(25,113,194,0.14);color:#1971c2;">Partner: Glasgow Waters (Peel Waters)</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2026–</span>
</p>

**Bridging Research and Practice for Glasgow Waterfront Regeneration** (ESRC IAA Private Sector Mobility Programme, 2026–2027; led by Dr Mingyu Zhu, with me as Co-I) opens a new collaboration with [Glasgow Waters](https://glasgowwaters.co.uk/) — the residential-led regeneration by [Peel Waters](https://www.peelwaters.co.uk/portfolio/glasgow-waters/) of more than 100 acres of former dockland on the Clyde, connecting the city centre and the West End. The 12-week placement embeds lab research assistant [Xingyi Du]({{ '/people/#xingyi-du' | relative_url }}) part-time with the Glasgow Waters team, to understand from a developer's perspective the practical questions that shape waterfront development — mobility and accessibility, infrastructure and energy capacity, decarbonisation, planning and commercial viability — and to turn them into focused research questions for the University. The placement aims to:

- co-develop briefs for Master's student projects in the 2026/27 academic year, starting from themes such as walking and cycling connectivity, public transport links, and footfall and accessibility around the waterfront developments;
- connect the developer's emerging needs with expertise across the University in urban analytics, mobility, energy and sustainable urban development; and
- build a pipeline for longer-term collaboration — further placements, collaborative research, links with the Glasgow Riverside Innovation District and, potentially, a Knowledge Transfer Partnership.

It extends our Clyde-corridor work with the port and public-sector partners (above) to a major private-sector developer. *(Case study in development.)*

<h3 style="margin-top:1.6rem;">Glasgow Low Emission Zone</h3>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(95,61,196,0.14);color:#5f3dc4;">Policy: Glasgow City Council Low Emission Zone</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2024–</span>
</p>

Our study [*Did the implementation of the Low Emission Zone in Glasgow change the traffic flow and air quality?*](https://doi.org/10.32866/001c.123382) (Findings, 2024) provided one of the first independent evaluations of Glasgow's LEZ after enforcement began in June 2023, using the city's SCOOT traffic sensor network and air-quality monitoring data: normalised NO₂ fell by 25–35% on High Street and 9–13% on Hope Street while traffic volumes stayed broadly stable — early evidence that the LEZ discourages high-emission vehicles in the city centre. The findings were reported by **BBC Radio Scotland**, **Heart Radio** ([interview]({{ '/research/' | relative_url }})), **the Scotsman**, the Glasgow Chamber of Commerce, and Glasgow City of Science and Innovation, and are featured as a UBDC [impact story](https://www.ubdc.ac.uk/impact-story/air-quality-has-improved-in-low-emission-zones) (see also the project page [Glasgow Low Emission Zone Impact](https://www.ubdc.ac.uk/research-theme/city-modelling-sensing/low-emission-zone)). Glasgow City Council's own monitoring later corroborated this trajectory: the [2025 Air Quality Annual Progress Report](https://glasgow.gov.uk/article/13535/City-centre-air-pollution-drops-by-a-third-following-LEZ-enforcement), presented to the council's Net Zero and Climate Monitoring Committee in August 2025, recorded a 34% reduction in NO₂ within the LEZ against 2022 and the city's first-ever full compliance with statutory air-quality objectives. *(Case study in development.)*

<h3 style="margin-top:1.6rem;">Sensing Gorbals — community heat and air quality at the LEZ fringe</h3>

<p style="margin:4px 0 10px;">
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;font-weight:600;background:rgba(232,89,12,0.14);color:#e8590c;">Partners: Crossroads Youth &amp; Community Association · New Gorbals Housing Association</span>
  <span style="display:inline-block;padding:2px 10px;border-radius:1rem;font-size:0.8em;border:1px solid rgba(128,128,128,0.4);">2025–</span>
</p>

**[Sensing Environmental Changes at the fringe of the new Glasgow LEZ](https://www.gla.ac.uk/research/az/sustainablesolutions/ourprojects/gallant/innovationfundprojects/sensingchangeheatandairqualityinthegorbals/)** (GALLANT Innovation Fund) is an ongoing community sensing campaign monitoring heat and air quality in the Gorbals — a neighbourhood sitting just outside the Low Emission Zone boundary — co-designed and co-funded with the [Crossroads Youth &amp; Community Association](https://www.cyca.org.uk/). So far the team ([Xingyi Du]({{ '/people/#xingyi-du' | relative_url }}) and [Dr Yunbei Ou]({{ '/people/#yunbei-ou' | relative_url }})) has installed **ten fixed sensors** around the neighbourhood — mounted mainly on the Gorbals' wooden bee posts — which measured continuously through the summer 2026 heatwaves; run **two community workshops** with local residents; and launched a **portable sensing campaign** with Atmotube PRO 2 wearable monitors. After residents raised concerns through CYCA about overheating and poor air quality inside their homes that summer, the research is now being extended indoors: a winter campaign takes monitoring into 20–40 homes, linking indoor conditions to dwelling characteristics and EPC ratings. The project connects the LEZ evaluation work above to the neighbourhood scale; see the UBDC project page [Environmental Change in Glasgow's Gorbals](https://www.ubdc.ac.uk/research-theme/city-modelling-sensing/environmental-change-in-glasgows-gorbals).

**New for 2026–27 — from sensing to action.** A follow-on ESRC IAA award, **From Sensing Change to Real World Action: Addressing Overheating, Underheating, and Air Pollution Issues in Gorbals** (2026–2027; PI, with Co-I [Xingyi Du]({{ '/people/#xingyi-du' | relative_url }})), brings [New Gorbals Housing Association](https://newgorbalsha.org.uk/) — a community-controlled social landlord managing more than 2,500 homes — into the existing collaboration with CYCA. Rather than collecting more data, the project puts the evidence to work: the partners first agree the practical questions that matter most for housing, neighbourhood and community priorities; the team then translates the sensing evidence into accessible maps, visualisations and short evidence briefs, tested and refined with NGHA, CYCA and residents; and a baseline-and-follow-up evaluation documents how the evidence informs housing management and adaptation, tenant support, resident engagement, and discussions with Glasgow City Council on monitoring and environmental improvement around the LEZ boundary. The Gorbals serves as a place-based test case that other social landlords and community organisations could adapt. *(Case study in development.)*

<div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;margin:12px 0 4px;">
  <img src="{{ '/assets/img/impact/gorbals-workshop.jpg' | relative_url }}" alt="Community workshop with Gorbals residents" style="width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:8px;" loading="lazy">
  <img src="{{ '/assets/img/impact/gorbals-beepost.jpg' | relative_url }}" alt="Environmental sensor mounted on a wooden bee post in the Gorbals" style="width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:8px;" loading="lazy">
  <img src="{{ '/assets/img/impact/gorbals-sensors.jpg' | relative_url }}" alt="A batch of outdoor environmental sensors being prepared for deployment" style="width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:8px;" loading="lazy">
</div>
