# Why intermittent stalls end in "No Trouble Found" / "Could Not Duplicate," and what evidence works

Method note: This session could not fetch full pages. Every WebFetch call failed with DNS errors (nhtsa.gov, consumer.ftc.gov, motor1.com, ginsburglawgroup.com were all unreachable). All findings below come from WebSearch result summaries and excerpts. The URLs are real search hits, but quotes have not been checked against the full page. Before publishing any figure, re-verify it at the source. Items marked ANECDOTE come from forums, law-firm marketing, or single news stories.

## 1. How common is "could not duplicate" for stall/shutdown complaints, and why?

### Takeaway
I found no authoritative current rate of "no fault found" (NFF) for automotive stalling complaints. The available evidence is qualitative. Dealers often say that with no stored DTC and no reproduction on a test drive, warranty will not pay. Electrical and electronic faults are the category most associated with NFF and returns. Several 2022-2024 NHTSA probes show real no-code-style stalls caused by 12V battery degradation and low-voltage charging logic.

### Cited Findings
- A Hyundai dealer employee quoted by Motor1 said that if there are no codes and the problem can't be replicated, "the warranty unfortunately will not cover it." (ANECDOTE / single quote) — [Motor1](https://www.motor1.com/news/771432/womans-jeep-lemon-law-claim/)
- Lemon-law firms describe dealers routinely writing "could not duplicate," "no problem found," or "operating as designed" on intermittent complaints such as stalling, warning lights, and electrical glitches (advocacy sources) — [Ginsburg Law Group](https://ginsburglawgroup.com/2026/07/what-should-you-do-if-the-dealer-says-no-problem-found/); [Allen Stewart](https://allenstewart.com/how-lemon-law-attorneys-challenge-manufacturer-no-defect-found-diagnoses/)
- An industry survey of 98 warranty professionals (2006) found all OEM respondents reported NFF rates below 50%, with suppliers reporting higher rates. The stated reason: "Parts do not test well outside of the vehicle." This is dated and reflects self-reported perception — [Warranty Week, June 13 2006](https://www.warrantyweek.com/archive/ww20060613.html)
- A parts-warranty survey reported technicians cited electrical parts as the category most prone to warranty returns. An executive blamed incorrect or incomplete diagnosis tied to growing vehicle electronics — [MOTOR Editor's Report](https://www.motor.com/wp-content/uploads/EditorsReport_0514.pdf)
- An HP Tuners diagnostic manual notes that when a fault is intermittent, following DTC tables "may result in the replacement of a good part." This is general diagnostic guidance, not OEM-specific — [HP Tuners Intermittent Diagnostics](https://docs.hptuners.com/CORE_ECU_Diagnostic_Manual/08_Intermittent_Diagnostics/Intermittent_Diagnostics/)
- **Auto start-stop confusion.** Motor1 reported a Ford owner's apparent catastrophic failure was auto start-stop "working exactly as designed" (ANECDOTE) — [Motor1](https://www.motor1.com/news/792089/ford-starer-vs-auto-start/). A UK Mazda dealer found no fault in an intermittent stop/start case. The dealer said electrical loads (heated rear screen, A/C) affect whether the system activates, and a real fault would set a warning light (UK, ANECDOTE) — [Carbuyer](https://carbuyer.co.uk/news/147843/watchdog-driver-baffled-by-intermittent-stopstart)
- **Real start-stop stalls exist.** A Honda idle-stop class action alleges engines stall and that repairs don't fix it (allegations, not findings) — [Autobody News](https://www.autobodynews.com/regional/midwest-regional-news/honda-idle-stop-class-action-lawsuit-alleges-engines-stall); [complaint PDF](https://classaction.org/media/bolooki-v-honda-motor-company-limited-et-al.pdf). A Toyota Corolla Cross complaint described the message "engine stopped, press brake firmly to restart" with a continuous beep. That pattern differs from a normal auto-stop (ANECDOTE, via search summary) — [Motor1 search result](https://www.motor1.com/news/768209/woman-returns-f-150-30-minutes-later/)
- A TSB-type document describes a case where "the technician observed no fault codes" but stop-start was misbehaving, with diagnosis relying on scan-tool auto-stop inhibit data — [NHTSA TSB MC-11002034](https://static.nhtsa.gov/odi/tsbs/2024/MC-11002034-0001.pdf)

### Inferences
- An evidence report has to separate a true stall from a normal auto-stop. Useful markers: RPM drops to 0 while vehicle speed is above 0, the auto-stop status/inhibit PID if available, gear and brake state, dash messages, and whether the vehicle self-restarted.
- Without a stored DTC and with no reproduction, the dealer has nothing billable to warranty. Owner-captured data that pins down conditions (voltage, RPM, speed, fuel trims, time) is aimed at exactly that gap.

### Gaps
- I found no published 2022-2026 rate of CND/NFF outcomes for stalling complaints from NHTSA, Consumer Reports, J.D. Power, or OEMs.
- I found no Consumer Reports or Car and Driver article in this session specifically quantifying "could not duplicate" outcomes.

## 2. What do dealers and manufacturers accept as evidence? Examples of owners using video or OBD logs

### Takeaway
The repair order (RO) record is the foundation. Each visit with the complaint written in detail counts in most lemon-law frameworks even when the dealer writes "no problem found." Owner video, date-stamped photos, and tow receipts are cited by lemon-law attorneys as helpful. I found no documented, verifiable case where an owner's own OBD data log was the decisive evidence for a repair or buyback.

### Cited Findings
- Texas DMV guidance: the problem should be fully described on the repair order and confirmed by the owner — [TxDMV Lemon Law](https://www.txdmv.gov/motorists/consumer-protection/lemon-law)
- Texas administrative decisions treat a failure to repair as not counting as a repair attempt when the consumer caused the failure. That is the main exception dealers can raise — [TxDMV OAH decision 19-0014439](https://ftp.txdmv.gov/pub/txdmv-info/oah/actions/19-0014439_CAF.pdf)
- Massachusetts requires a dated, itemized bill for any repair work, including warranty work — [Mass.gov New Car Lemon Law guide](https://www.mass.gov/guides/new-and-leased-car-lemon-law)
- California DCA lemon law Q&A covers repair attempts and arbitration (contents not verified in this session) — [CA DCA lemon law Q&A](https://www.dca.ca.gov/acp/pdf_files/lemonlaw_qa.pdf)
- Attorney claim (advocacy): a CND visit still counts as a repair opportunity if the paperwork shows the complaint clearly — [Ginsburg Law Group](https://ginsburglawgroup.com/2026/07/what-should-you-do-if-the-dealer-says-no-problem-found/); [terms.law](https://terms.law/2025/12/04/california-lemon-law-demand-letters/)
- ANECDOTE (law-firm account): a client date-stamped photos of dashboard warnings, odometer readings, and towing receipts, and "made video recordings of the stalling events" — [Allen Stewart](https://allenstewart.com/how-lemon-law-attorneys-challenge-manufacturer-no-defect-found-diagnoses/)
- ANECDOTE (law-firm case results): a 2018 Infiniti Q50 stalling issue "could not be replicated during the test drive" but qualified as a lemon after repeated visits — [Lemon Law Experts](https://lemonlawexperts.com/case-results/2018-infiniti-q50-qualifies-as-lemon-under-california-law/). A 2022 VW Golf R kept stalling after a fuel pump replacement and was bought back — [Lemon Law Experts](https://lemonlawexperts.com/case-results/volkswagen-buys-back-2022-golf-r-with-engine-and-fuel-pump-problems/)
- Inside a dealer, the accepted "data" artifact is an OEM scan-tool session file sent to the manufacturer's technical assistance center. GM bulletins tell technicians to email GDS2 session logs labeled with TAC case number, last 8 of VIN, and snapshot type. A March 2026 bulletin warns not to "Save As" .csv because TAC cannot view it — [GM TechLink](https://gm-techlink.com/?p=11601); [NHTSA-hosted GM bulletin 2026](https://static.nhtsa.gov/odi/tsbs/2026/MC-11030091-0001.pdf)
- Lemon-law arbitration programs are audited by the FTC (BBB AUTO LINE, NCDS) — [FTC 2021 BBB AUTO LINE audit](https://www.ftc.gov/system/files/ftc_gov/pdf/2021-audit-of-bbb-auto-line.pdf); [FTC 2024 NCDS audit](https://www.ftc.gov/system/files/ftc_gov/pdf/2024-ncds-national-ftc-audit-final.pdf)

### Inferences
- What makes evidence count is whether it ends up on the RO and in the OEM's case file. An owner report helps most when it gives the service writer exact wording to transcribe ("customer states engine shut off at 42 mph, RPM went to 0, battery voltage 10.9 V, restarted after 2 attempts, see attached log/video timestamps"). It should also ask for a TAC/tech-line case.
- Owner logs are a new kind of evidence. Formats matching what OEM engineers already use (time-series CSV with PID names, units, sample rate, VIN, timestamps, before/after the event) are more likely to be forwarded than screenshots.
- Video plus a time-synced data log answers both "did it happen" and "what was the vehicle doing."

### Gaps
- I found no verifiable news or court example where a consumer OBD-II log (e.g., Torque, OBDLink, BlueDriver) was cited as the reason for a repair, buyback, or recall.
- I found no manufacturer policy stating whether customer-supplied data logs are accepted or ignored.

## 3. How NHTSA complaints feed investigations; how to file

### Takeaway
NHTSA does not publish a fixed complaint threshold. ODI screens complaints (Vehicle Owner Questionnaires, VOQs) for trends and severity. A few severe complaints can be enough, and many minor ones may not be. Recent stall/power-loss Preliminary Evaluations were opened on roughly 30-80 VOQs plus manufacturer Early Warning data. Complaints are filed at NHTSA.gov ("Report a Safety Problem") or at 888-327-4236.

### Cited Findings
- NHTSA investigation types: Defect Petition, Preliminary Evaluation (PE), Recall Query (RQ), Engineering Analysis (EA). Stated target durations: Defect Petition 4 months, PE 8 months, RQ 8 months, EA 18 months — [NHTSA Resources Related to Investigations and Recalls](https://nhtsa.gov/resources-investigations-recalls)
- NHTSA's FAQ asks "How many complaints does it take to open an investigation?" The answer could not be retrieved this session. Secondary sources say staff continuously analyze reports for "an unusual number of complaints" and whether they represent a trend, and that a few complaints indicating a significant safety issue can suffice — [NHTSA Resources page](https://nhtsa.gov/resources-investigations-recalls); [Edmunds](https://edmunds.com/car-safety/how-nhtsa-gets-cars-recalled.html); [Cars.com](https://www.cars.com/articles/2014/07/how-a-vehicle-safety-complaint-becomes-a-recall)
- Scale (secondary source, verify): in 2019 NHTSA received 75,267 consumer complaints, 32,482 needed further substantive review, and 88 investigations were opened — [forcar.org](https://forcar.org/blog/nhtsa-defect-investigations-decline/) (UNCONFIRMED, secondary)
- Complaint quality matters. Defect petitions are denied after technical review. For example, a petition citing 232 complaints was denied after event-data review showed driver pedal misapplication — [Federal Register 2021-00501](https://www.federalregister.gov/documents/2021/01/13/2021-00501/denial-of-motor-vehicle-defect-petition)
- Case examples of stall/power-loss probes (2022-2024 vehicles):
  - Ford Bronco PE24002 (opened Jan 2024) was based on 31 VOQs plus Early Warning field reports alleging loss of motive power. It led to recall 24V-267 covering 456,565 MY2021-2024 Broncos, tied to 12V battery failure. A follow-on Recall Query (RQ24014) found prior software remedies could not detect battery failures quickly enough. It also found a PCM calibration did not let the alternator react fast enough to a low battery — [NHTSA PE24002 opening](https://static.nhtsa.gov/odi/inv/2024/INOA-PE24002-10339.pdf); [PE24002 closing](https://static.nhtsa.gov/odi/inv/2024/INCLA-PE24002-12813.pdf); [RQ24014 opening](https://static.nhtsa.gov/odi/inv/2024/INOA-RQ24014-27686.pdf)
  - Hyundai Ioniq 5 PE23011 (opened June 2023) covered loss of power linked to low 12V auxiliary battery charging from an ICCU fault. It closed with recall 24V-204 (MY2022-2023 Ioniq 5, MY2023 Ioniq 6) — [PE23011 closing](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
  - Ram 1500 / Jeep Wagoneer 2022 5.7L eTorque PE24018 "Engine Stall With Intermittent Restart" (opened July 19, 2024) covered about 150,000 vehicles and 80 complaints. It concerns "electrical concerns causing the engine to shutdown with intermittent ability to restart." A later document lists 526 reports / 482 unique VINs (scope unclear). Status was open per the last available result — [PE24018 opening](https://static.nhtsa.gov/odi/inv/2024/INOA-PE24018-15183.pdf); [PE24018 later document](https://static.nhtsa.gov/odi/inv/2024/INRD-PE24018-21132.pdf); [CarComplaints summary](https://carcomplaints.com/Ram/1500/2022/investigations/engine-stall-with-intermittent-restart-pe24018.shtml)
  - Separate recall 23V-265 (2021 Ram 1500 5.7L eTorque): PCM software caused an incorrect fuel mixture and engine stall. It is a software-caused stall — [search summary of NHTSA recall docs](https://static.nhtsa.gov/odi/rcl/2024/RCLRPT-24V199-9452.PDF) (recall number via search summary; verify at nhtsa.gov/recalls?nhtsaId=23V265)
  - Chevrolet Volt PE23022 (older MY2016-2019) covered stall/reduced power/no start and closed after GM Special Coverage N232432680 (Mar 2024) — [PE23022 closing](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23022-11305.pdf)
- PE opening/information-request letters ask manufacturers for counts of consumer complaints and field reports. That means a complaint filed with NHTSA reaches the OEM's own count during an investigation — [NHTSA PE24007 IR letter](https://static.nhtsa.gov/odi/inv/2024/INIM-PE24007-12600P1.pdf)
- **How to file:** On NHTSA.gov, select "Report a Safety Problem," or call the Vehicle Safety Hotline, 888-327-4236. The VIN is described as not required but "critical to proper evaluation." Filers are asked whether to share details, including VIN and identity, with the manufacturer. Complaints go into a public database after personal information is removed — [NHTSA consumer alert](https://www.nhtsa.gov/press-releases/consumer-alert-nhtsa-encourages-you-report-your-vehicles-safety-issues); [Edmunds how-to](https://edmunds.com/car-safety/how-to-file-a-complaint-about-your-vehicle.html); [Consumer Reports how-to (paywalled)](https://www.consumerreports.org/cars/car-safety/how-to-write-a-car-safety-complaint-to-nhtsa-a6763188033)
- Public complaint PDFs can include attachments (e.g., static.nhtsa.gov/complaints/.../...-0007.pdf), which suggests owners can attach documents — [example complaint attachment](https://static.nhtsa.gov/complaints/11483059/11483059-0007.pdf) (content not verified)

### Inferences
- A tool should help owners file a VOQ that includes: VIN, consent to share with the manufacturer, speed at the event, whether power steering/brakes were affected, whether it restarted, dealer RO numbers with CND outcomes, and a factual narrative. Investigators screen VOQ narratives for safety severity (loss of motive power at speed) and pattern.
- Similar VOQs on the same model/powertrain are what produce a trend. Clear, consistent symptom language (e.g., "loss of motive power," "engine stall while driving," "12V battery/low voltage warning") makes complaints easier to cluster.

### Gaps
- I could not retrieve NHTSA's verbatim answer to "How many complaints does it take?"
- I could not verify the current online form's required fields or whether file attachments are accepted on the 2026 form.

## 4. OEM dealer data recorders for intermittent faults (shows the approach is accepted)

### Takeaway
Major OEMs give dealers recorders that log vehicle data during real driving to catch intermittent faults: Ford VCM II "Customer Flight Recorder," Hyundai/Kia GDS VCI "Flight Record"/"Driving Data Record" with trigger module, GM GDS2/MDI session snapshots sent to TAC, and Toyota Techstream multi-frame freeze-frame and recording. Dealer use for a specific customer is discretionary. One columnist reported a dealer and Ford corporate declining to loan a flight recorder.

### Cited Findings
- **Ford/Rotunda VCM II:** "all VCM II's will operate as a Customer Flight Recorder (CFR)" with optional pendant cable 164-R9806, replacing the older Vehicle Data Recorder (VDR). USB is used to set up the VCM II to function as a CFR — [IATN Rotunda VCM II history](https://iatn.net/reviews/rotunda/vcm-ii/history); [ManualsLib Ford VCM II](https://www.manualslib.com/manual/1376826/Ford-Vcm-Ii.html?page=3)
- ANECDOTE: a Mercury News columnist recommended a dealer loan a Ford VCM-2 customer flight recorder for an intermittent drivability problem. The dealer and Ford corporate declined — [Mercury News via PressReader, 2018](https://www.pressreader.com/usa/the-mercury-news-weekend/20180504/282286730892461)
- **Hyundai/Kia GDS VCI:** has a "Flight Record" mode with a trigger module that powers the VCI at ignition-on and records selected sensor data while driving, "especially when dealing with intermittent conditions." VCI II has "Driving Data Record" for recording data while driving, analyzed afterward on the tablet — [GDS VCI manual (ManualsLib)](https://www.manualslib.com/manual/1362163/Gds-Vci.html); [OBDII365 trigger module guide (third party)](https://blog.obdii365.com/2015/04/13/how-to-use-the-trigger-module-of-hyundai-kia-gds-vci-v2-02-fm2-07/); [GIT Hyundai user guide](https://cdn.shopify.com/s/files/1/0522/0751/7864/files/GIT_Hyundai_UserGuide.pdf)
- **GM:** GDS2 records diagnostic data in session history, viewable later under "Review Stored Data." TAC requests session logs, and an MDI/MDI 2 must be used when getting TAC help. The relevant bulletin is PIP4902 (latest PIP4902V, March 2026) — [GM TechLink](https://gm-techlink.com/?p=11601); [GM MDI 2 User Guide](https://gsitlc.ext.gm.com/userguides/GM_MDI_2_User_Guide.pdf); [NHTSA-hosted GM bulletin](https://static.nhtsa.gov/odi/tsbs/2025/MC-11019693-0001.pdf)
- **Toyota Techstream:** can show multiple freeze-frame records about 0.5 s apart from before, at, and after DTC set (five sets on some engines). Toyota also has "vehicle control history" stored in ECUs — [Snap-on Toyota Multiple Freeze Frame](https://www.snapon.com/Diagnostics/US/KB/Toyota-Multiple-Freeze-Frame.htm); [VehicleServicePros: Toyota vehicle control history](https://vehicleservicepros.com/service-repair/diagnostics-and-drivability/article/21198694/understanding-toyotas-vehicle-control-history); [NHTSA PE21005 doc referencing frames -1/0/+1](https://static.nhtsa.gov/odi/inv/2021/INRD-PE21005-17310.pdf)
- Technician best practice for intermittent faults: check stored factory data first, set up a recording with chosen PIDs before the drive, and use event markers/triggers — [VehicleServicePros "Catch the Fault Before It Disappears"](https://www.vehicleservicepros.com/service-repair/article/55419005/catch-the-fault-before-it-disappears)

### Inferences
- OEM tools establish that "record PIDs over real driving, with an event marker, then send the file to engineering" is standard practice. An owner tool that copies this structure (pre/post-event buffer, event marker button, PID list, VIN, timestamps) speaks the dealer's language.
- Freeze frame only captures data when a DTC sets. No-code stalls leave no freeze frame, which is why continuous or rolling-buffer logging matters.

### Gaps
- I found no current (2022-2026) official Ford, GM, or Toyota TSB that instructs dealers to install a flight recorder for intermittent stall complaints. Procedures sit in paywalled service information (Ford PTS, GM SI, Toyota TIS).
- I could not confirm the current name or availability of GM's dedicated recording mode on MDI 2.

## 5. Can a plugged-in OBD-II adapter cause problems a dealer could cite? Magnuson-Moss facts

### Takeaway
Yes. Leaving OBD-II dongles plugged in is widely reported to cause 12V parasitic drain, by keeping modules awake or through poor-quality units. That is directly relevant because low 12V voltage is itself a stall cause, so a dealer could plausibly blame the logger. Under Magnuson-Moss, per FTC consumer guidance, a dealer or manufacturer must show that an aftermarket part caused the problem before denying warranty coverage. Merely using one does not void the warranty.

### Cited Findings
- Plugged-in OBD devices (Bluetooth scanners, insurance trackers such as Progressive Snapshot) can bypass vehicle sleep modes and cause parasitic draw. A mechanic traced repeated dead batteries to a Bluetooth OBD dongle (ANECDOTE/news) — [Motor1](https://www.motor1.com/news/775451/mechanic-solves-toyota-dead-battery-mystery/)
- Forum reports (ANECDOTE): a BAFX dongle made relays click every few seconds and slowly discharged the battery. A dongle drained a Nissan Leaf 12V battery overnight. Active app polling prevents the car from sleeping. Premium adapters with auto-sleep reportedly can stay plugged in for months — [AudiWorld](https://www.audiworld.com/forums/s4-rs4-b5-platform-discussion-6/psa-leaving-your-dongle-plugged-into-obdii-port-will-drain-your-battery-1585347/); [MyNissanLeaf](https://www.mynissanleaf.com/threads/obdii-dongle-causes-12v-battery-failure.33139/); [PriusChat](https://www.priuschat.com/goto/post?id=2371060)
- No source found documenting CAN-bus disruption by consumer OBD adapters on 2022-2026 vehicles (see Gaps).
- **FTC/Magnuson-Moss:** "Simply using an aftermarket or recycled part does not void your warranty." The "manufacturer or dealer must show that the aftermarket or recycled part caused the need for repairs before denying warranty coverage." If a defective or improperly installed aftermarket part damages a covered part, coverage for that part can be denied, but the rest of the warranty stays in effect — [FTC consumer guidance: Auto Warranties, Routine Maintenance, and Repairs](https://consumer.ftc.gov/articles/auto-warranties-routine-maintenance-and-repairs) (quoted via search summary)
- **Tie-in prohibition:** warrantors generally cannot condition coverage on using specified brand parts or service unless those parts/services are provided free or the FTC grants a waiver. Language like "This warranty is void if service is performed by anyone other than an authorized 'ABC' dealer..." is prohibited where parts/service aren't covered by the warranty. Violation of Magnuson-Moss is a violation of Section 5 of the FTC Act — [FTC 2015 Federal Register notice on Magnuson-Moss interpretations](https://www.ftc.gov/system/files/documents/federal_register_notices/2015/05/150522mag-mossfrn.pdf); [FTC 2018 press release warning six companies](https://www.ftc.gov/news-events/news/press-releases/2018/04/ftc-staff-warns-companies-it-illegal-condition-warranty-coverage-use-specified-parts-or-services)
- Industry summary of the same FTC stance on when dealers/OEMs can refuse warranty claims — [Auto Remarketing](https://www.autoremarketing.com/ar/ftc-emphasizes-stance-when-dealersoems-can-refuse-warranty-claims); [Auto Care Association](https://www.autocare.org/government-affairs/issues/magnuson-moss-warranty-act/)
- FTC 2021 "Nixing the Fix" report criticized anti-competitive repair restrictions (via SEMA summary) — [SEMA News](https://www.sema.org/news-media/magazine/2021/08/federal-trade-commission-report-criticizes-anti-competitive-repair)

### Inferences
- The tool should log its own presence and behavior so it can't plausibly be blamed: adapter model, connect/disconnect times, sleep/auto-off behavior, and key-off voltage trend, to show it was not draining the battery. Recommend owners unplug when parked or use adapters with verified low-current sleep. Before going to the dealer, owners should remove the adapter and say it was used.
- Because 12V sag is both a leading suspected stall cause and the exact symptom a dongle can create, key-off/parked voltage logs are central evidence. They can either point to the vehicle's battery or charging logic or rule out the logger.

### Gaps
- I found no authoritative documentation (OEM TSB or NHTSA) of consumer OBD adapters causing CAN-bus errors or stalls in 2022-2026 vehicles, and no OEM TSB warning against aftermarket OBD devices. Some OEMs have issued such bulletins historically, but none were found this session.
- I could not quote FTC text directly. Fetches failed, so wording came via search summaries.

## 6. Which failures are most often behind no-code stalls?

### Takeaway
I found no statistical breakdown. NHTSA investigations of 2021-2024 vehicles repeatedly point to 12V battery degradation or low-voltage charging and power-management logic (Ford Bronco/Maverick/Bronco Sport, Hyundai Ioniq 5/6 ICCU, Ram/Wagoneer eTorque electrical) and to PCM software (Ram 23V-265 fuel mixture). Fuel delivery (fuel pump) appears in individual buyback cases.

### Cited Findings
- 12V battery / charging: Ford Bronco 24V-267 (456,565 vehicles) and RQ24014 (sudden 12V battery degradation during the drive cycle, with a PCM calibration that limited alternator response) — [PE24002 closing](https://static.nhtsa.gov/odi/inv/2024/INCLA-PE24002-12813.pdf); [RQ24014](https://static.nhtsa.gov/odi/inv/2024/INOA-RQ24014-27686.pdf)
- 12V auxiliary charging via ICCU fault: Hyundai Ioniq 5/6, recall 24V-204 — [PE23011 closing](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
- Electrical shutdown with intermittent restart: 2022 Ram 1500 / Wagoneer eTorque PE24018 — [PE24018 opening](https://static.nhtsa.gov/odi/inv/2024/INOA-PE24018-15183.pdf)
- Software: 2021 Ram 1500 eTorque PCM software causing incorrect fuel mixture and stall (recall 23V-265, via search summary) — [CarComplaints PE24018 page referencing related recalls](https://carcomplaints.com/Ram/1500/2022/investigations/engine-stall-with-intermittent-restart-pe24018.shtml)
- Fuel delivery (ANECDOTE, law-firm case): 2022 VW Golf R stalling continued after fuel pump replacement, followed by a buyback — [Lemon Law Experts](https://lemonlawexperts.com/case-results/volkswagen-buys-back-2022-golf-r-with-engine-and-fuel-pump-problems/)
- EV power loss probes (Porsche Taycan, Ioniq 5) show "loss of motive power" is the NHTSA term covering EV shutdowns — [InsideEVs Taycan](https://insideevs.com/news/508890/nhtsa-investigation-taycan-power-loss/); [InsideEVs Ioniq 5](https://insideevs.com/news/672869/nhtsa-opens-safety-probe-2022-hyundai-ioniq-5-power-loss/)

### Inferences
- The minimum useful PID set for a no-code-stall evidence report: control-module voltage (high sample rate around the event), RPM, vehicle speed, engine load, fuel trims and fuel rail pressure (if exposed), coolant temp, throttle/pedal position, gear, auto start-stop status, and DTC/pending-DTC poll results before and after the event. Add GPS/time and video timestamps. Also log key-off voltage overnight.
- Battery-related stalls can show voltage dips that last too short a time for a slow 1 Hz logger to catch. Sample rate and buffer around the event should be stated in the report.

### Gaps
- I found no dataset ranking root causes of no-code stalls (e.g., from NHTSA complaint coding, OEM warranty data, or J.D. Power).
- I did not verify NHTSA closing status for PE24018 as of December 2026.
