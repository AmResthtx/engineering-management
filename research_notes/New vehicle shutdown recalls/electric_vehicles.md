# Loss of drive power / shutdown while driving in fully electric vehicles (US, MY ~2022-2026)

Method note (read first): research was done through web search on 2026-12-10. Direct fetches of static.nhtsa.gov and insideevs.com failed because those hosts are not allowed by this session's network settings. Many facts below therefore come from search-result excerpts of NHTSA PDFs, NHTSA mirrors (auto-recalls.justia.com) and news articles, not from reading the full documents. Items marked **[UNVERIFIED]** were seen only in a search summary or conflict between sources. Campaign numbers below are ones that appeared in NHTSA document URLs or recall mirrors. None was invented. Numbers the brief suggested (e.g. "24V-123", "22V-114", "24V-051", "24V-205", "24V-924") did NOT turn up as matches and should not be used.

## 1. Which EVs have had recalls or NHTSA ODI investigations for loss of motive power, 2022-2026 (with stated cause and population)

### Takeaway
The largest and best-documented EV power-loss defect is the Hyundai/Kia/Genesis E-GMP ICCU failure. It produced NHTSA investigations PE23011/PE23012 and two rounds of recalls (Hyundai/Genesis 24V-204 then 24V-868; Kia 24V-200 then 24V-867), about 208,000 vehicles in the second round. Other recalls include Ford HV battery junction box / contactor recalls (Mach-E 22V-412 and follow-ons, under recall query RQ23-004; F-150 Lightning 24V-144 / 25V-272), VW ID.4/Audi Q4 12V-charging recall (25V-125), and software or HV-interlock recalls from Lucid, Fisker, BMW, Mercedes, Nissan, Tesla (Cybertruck inverter 24V-832), GM Ultium and Rivian. Root causes fall into three groups: (a) 12V supply failure (DC-DC/ICCU/OBC), (b) HV contactor/junction box/interlock opening, and (c) software forcing a protective "limp" or shutdown mode.

### Cited Findings

**Hyundai / Genesis (E-GMP, ICCU)**
- NHTSA ODI opened PE23011 on June 8, 2023, after reports of lost motive power in 2022 Hyundai Ioniq 5s. It closed the probe on April 17, 2024. ODI found the ICCU can be damaged by overcurrent, end-of-charge overvoltage and thermal loading, which can blow its fuse and eventually cause loss of all motive power. — [NHTSA PE23011 closing resume (search excerpt)](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
- ODI's preliminary finding: "over-current within the ICCU...can damage transistors (FET) in the LDC (DC-to-DC converter) resulting in the inability to recharge the 12V battery." The fault can set DTC P1A9096 "DC/DC Converter Input Voltage Sensor Fault." — [NHTSA PE23011 opening resume (search excerpt)](https://static.nhtsa.gov/odi/inv/2023/INRD-PE23011-10554.pdf); [PE23011 closing resume](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
- Recall 24V-204 (Hyundai campaign 257 / Genesis 021G, March 2024): 98,878 MY2022-2024 Ioniq 5 plus 2023-2025 Ioniq 6 and Genesis GV60, GV70 Electrified and G80 Electrified. Total Hyundai + Genesis was about 145,000 (reported as 145,235 / 145,351). Cause: "electrical load conditions that could cause the internal transistor to fail," which blows the ICCU fuse and stops 12V charging. — [NHTSA 24V-204 Part 573](https://static.nhtsa.gov/odi/rcl/2024/RCRIT-24V204-8922.pdf); [WardsAuto](https://www.wardsauto.com/news/archive-auto-hyundai-recalls-ioniq5-genesis-models-145k-iccu-intergrated-charging-control-unit-nhtsa/733963/); [Green Car Reports](https://www.greencarreports.com/news/1145108_hyundai-recalls-145-000-ioniq-and-genesis-evs-for-loss-of-drive-power)
- The 24V-204 remedy branches on the DTC. If P1A9096 is stored, the ICCU and fuse are replaced. If no P1A9096 is stored, only an ICCU software update is done (Hyundai procedure 24-01-023H / 41D225R0). — [Justia mirror, Ioniq 5 24V-204](https://auto-recalls.justia.com/hyundai/ioniq-5/2022/24v204000); [NHTSA 24V-204](https://static.nhtsa.gov/odi/rcl/2024/RCRIT-24V204-8922.pdf)
- Recall 24V-868 (Hyundai campaign 272 / Genesis 025G, Nov 2024, amended 2024-12-05) replaces 24V-204 because vehicles already repaired under 24V-204 kept failing. Hyundai/Genesis portion is "nearly 180,000" vehicles per CarComplaints. Remedy: ICCU/fuse replacement as needed plus software to reduce overvoltage and electrical stress. — [NHTSA 24V-868 (RMISC)](https://static.nhtsa.gov/odi/rcl/2024/RMISC-24V868-4397.pdf); [CarComplaints](https://m.carcomplaints.com/news/2024/hyundai-iccu-failures-recall.shtml); [Autobody News](https://www.autobodynews.com/news/hyundai-issues-second-recall-due-to-iccu-failures-affecting-charging-drive-power)
- Combined second-round Hyundai + Genesis + Kia total was "over 208,000" EVs. Sources conflict on the split (180k + 63k does not equal 208k). — [Cars.com](https://www.cars.com/articles/208000-plus-hyundai-genesis-kia-evs-recalled-for-damaged-charging-unit-493101); [CBS News](https://www.cbsnews.com/amp/news/hyundai-kia-recall-208000-electric-vehicles-power-loss-issue); [Newsweek](https://www.newsweek.com/hyundai-kia-recall-electric-vehicles-loss-power-issue-1990311)
- **[UNVERIFIED]** One search summary said a "25V-272" was the Hyundai follow-up recall. This looks like a confusion with Hyundai's internal campaign "272" (which is NHTSA 24V-868). NHTSA 25V-272 is actually a Ford F-150 Lightning recall (see below). — [NHTSA 24V-868 "Campaign 272/025G"](https://static.nhtsa.gov/odi/rcl/2024/RMISC-24V868-4397.pdf); [Justia 25V-272 Lightning](https://auto-recalls.justia.com/ford/f-150-lightning-bev/2023/25v272000)
- **[UNVERIFIED]** One search summary said the vehicles have a software fail-safe that gives about 22-45 minutes of motive power after the initial fault. This could not be confirmed against the full NHTSA document. — [PE23011 resume (search summary only)](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
- Hyundai TSBs issued in 2026 relating to ICCU exist on NHTSA (MC-11033695, MC-11033693). Their content was not read. — [NHTSA TSB MC-11033695](https://static.nhtsa.gov/odi/tsbs/2026/MC-11033695-0001.pdf)
- In September 2026 a class action (Hagens Berman) said the ICCU was "twice-recalled" and still drains 12V batteries and causes power loss. One cited vehicle received multiple software updates, at least two 12V batteries and at least two ICCUs and still failed. These are allegations, not findings. — [BusinessWire, Hagens Berman](https://www.businesswire.com/news/home/20260924584862/en/Hagens-Berman-Hyundai-Kia-and-Genesis-EV-Owners-Sue-Over-Twice-Recalled-ICCU-Linked-to-Drained-12-Volt-Batteries-and-Loss-of-Vehicle-Power)
- No source found showing a new NHTSA investigation (PE/EA/RQ) into ICCU opened in 2025-2026. — (negative search result; see [CarComplaints](https://m.carcomplaints.com/news/2024/hyundai-iccu-failures-recall.shtml))

**Kia (E-GMP, ICCU)**
- PE23012 is the companion ODI investigation document, listed alongside the Kia ICCU recalls. Exact subject and population were not read. — [NHTSA PE23012 closing resume](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23012-18975.pdf)
- Recall 24V-200 (March 15, 2024): 48,232 MY2022-2024 EV6. The ICCU may be damaged and stop charging the 12V battery, which "can then discharge while driving and progressively reduce motive power." — [NHTSA 24V-200](https://static.nhtsa.gov/odi/rcl/2024/RCRIT-24V200-1254.pdf); [Justia EV6 24V-200](https://auto-recalls.justia.com/kia/ev6/2022/24v200000); [Green Car Reports](https://www.greencarreports.com/news/1145125_kia-ev6-recalled-for-loss-of-drive-power)
- Recall 24V-867 (Kia SC327): about 62,872 MY2022-2024 EV6. It expands and replaces 24V-200, so vehicles fixed under 24V-200 need the new remedy (inspect/replace ICCU and fuse, update ICCU software). — [NHTSA 24V-867](https://static.nhtsa.gov/odi/rcl/2024/RCAK-24V867-2367.pdf); [Justia EV6 24V-867](https://auto-recalls.justia.com/kia/ev6/2024/24v867000); [AOL/USA Today](https://www.aol.com/kia-recalls-over-62-000-175650685.html)
- No EV9 recall found. A Kia TSB (SA639, about December 2025) covers ICCU replacement on 2025 EV6 and 2026 EV9 built Feb 21-Sep 18, 2025, tied to DTC P2E9092 (battery charger fault). It is a TSB, not a recall. — [NHTSA TSB MC-11026822](https://static.nhtsa.gov/odi/tsbs/2025/MC-11026822-0001.pdf) **[content seen only as search summary]**

**Ford Mustang Mach-E**
- Recall 22V-412 (Ford 22S41, June 2022): 48,924 MY2021-2022 Mach-E. HV battery main contactors could overheat during DC fast charging and repeated wide-open-throttle events, which could cause loss of propulsion. First remedy was software that monitors contactor temperature and limits power. — [TechCrunch](https://techcrunch.com/2023/08/22/more-complaints-prompt-nhtsa-probe-of-ford-2022-mach-e-recall)
- NHTSA recall query RQ23-004 (2023) covers about 64,000 vehicles. It was based on 12 complaints of contactor failures on vehicles that had already received the recall fix, including one second junction-box failure 2 days after the update. A later Ford TSB called for replacing the HV Battery Junction Box (HVBJB). — [NHTSA RQ23-004 resume](https://static.nhtsa.gov/odi/inv/2023/INOA-RQ23004-4752.PDF); [TechCrunch](https://techcrunch.com/2023/08/22/more-complaints-prompt-nhtsa-probe-of-ford-2022-mach-e-recall)
- Ford 23S56 replaces the HVBJB on 2021-2022 extended-range and GT built May 27, 2020-May 24, 2022. The symptom is a "Stop Safely Now" message and loss of drive power, while 12V systems (brakes, steering, lights) keep working. — [MachEClub (owner forum posting recall text)](https://www.macheclub.com/threads/recall-information-high-voltage-battery-junction-box-23s56.6180/)
- 2025 follow-ons: Ford 25S14 (software for vehicles repaired incorrectly under the earlier recall). A July 2025 recall covers 239 MY2022 extended-range Mach-E built in a narrow May 2022 window, with HVBJB replacement. NHTSA numbers were not captured. — [Ford Authority, Mar 2025](https://fordauthority.com/2025/03/ford-mustang-mach-e-recalled-over-high-voltage-battery-contactor-issue/); [Ford Authority, Jul 2025](https://fordauthority.com/2025/07/2022-ford-mustang-mach-e-recalled-over-hv-battery-contactor-issue/)
- A separate small recall covers 2023-2025 Mach-E with incorrect Battery Energy Control Module (BECM) software that can cause sudden loss of drive power or a fire risk. NHTSA number not captured. — [ProblemsByVin](https://problemsbyvin.com/news/ford-recalls-2023-2025-mustang-mach-e-over-software-that-can-cause-loss-of-drive/) **[secondary source]**
- Not drive power, but relevant to 12V monitoring: NHTSA's Mach-E door investigation found that when the 12V battery drops below 8.4V, the front e-latches cannot unlock from inside. That probe closed in February 2025, and a further review opened May 20, 2025. — [search summary of Ford/NHTSA reporting](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V404-6081.pdf) **[UNVERIFIED linkage; source URL from same search; content not read]**

**Ford F-150 Lightning**
- Recall 24V-144 (Ford 24S11), MY2023 Lightning: HV battery junction box defect (loose or missing nuts in the HV pack per Transport Canada). "A 'Stop Safely Now' message may occur in the instrument cluster followed by loss of motive power." — [Justia 24V-144](https://auto-recalls.justia.com/ford/f-150-lightning/2023/24v144000); [NHTSA 24V-144 report](https://static.nhtsa.gov/odi/rcl/2024/RCLRPT-24V144-5392.PDF); [Transport Canada 2024124](https://recalls-rappels.canada.ca/en/alert-recall/transport-canada-recall-2024124-ford)
- Recall 25V-272 expands 24V-144 to additional 2023 Lightnings and adds electrical arcing / fire risk; loss of drive power remains a listed consequence. — [Justia 25V-272](https://auto-recalls.justia.com/ford/f-150-lightning-bev/2023/25v272000); [NHTSA 25V-272](https://static.nhtsa.gov/odi/rcl/2025/RCMN-25V272-6534.pdf)
- 25V-131 (2022-2024 Lightning) is a battery cell manufacturing defect causing internal short (fire risk). Loss of drive power was not confirmed for it. A 2025 Lightning software recall (about 950 units) for loss of drive power was mentioned in one summary; its NHTSA number was not captured. — [Justia 25V-131](https://auto-recalls.justia.com/ford/f-150-lightning-bev/2022/25v131000); [Motor1 2025 Ford recall list](https://www.motor1.com/news/767943/every-ford-recall-2025/) **[950-unit item UNVERIFIED]**
- 25V-863 (Dec 2025) covers 2022-2026 Lightning, 2024-2026 Mach-E and 2025-2026 Maverick: integrated park module may fail to engage park (rollaway, not power loss). — [NHTSA 25V-863](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V863-5550.pdf); [InsideEVs](https://insideevs.com/news/782537/ford-f150-lightning-mustang-mach-e-recall/)

**Volkswagen ID.4 / Audi Q4 e-tron**
- Recall 25V-125, 2024 ID.4: on-board charger (DC/DC function, NHTSA component "DC/DC converter") can stop charging the 12V battery, which leads to loss of drive power. Remedy is charger replacement. — [Justia 25V-125](https://auto-recalls.justia.com/volkswagen/id-4/2024/25v125000)
- A related recall covers 13,769 vehicles (2024 ID.4, 2024-2025 Audi Q4 e-tron) where the 12V battery may fail to charge. — [Notebookcheck](https://www.notebookcheck.net/Volkswagen-recalling-14-000-EVs-at-risk-of-losing-power-while-driving-in-the-US.976401.0.html); [Green Car Reports](https://www.greencarreports.com/news/1145949_vw-id-4-audi-q4-e-tron-recall-12v-issue-may-strand-drivers); [InsideEVs](https://insideevs.com/news/752979/volkswagen-audi-recall-ocdc-12v-charging/)

**GM Ultium (Cadillac Lyriq, Chevrolet Blazer EV, GMC Hummer EV)**
- **[UNVERIFIED]** 24V-320 (2024) was described in a search summary as a GM recall covering Blazer EV, Lyriq and others, where insufficiently insulated rear-drive-unit motor wires can contact and cause loss of drive power. The full text was not read, so the number and scope should be confirmed. — [Autoblog Blazer EV recalls page](https://www.autoblog.com/buy/2024-Chevrolet-Blazer+EV-RS__4dr_All_Wheel_Drive/recalls/)
- A 2023 GM recall covered GMC Hummer EV and Cadillac Lyriq for HV battery connection problems that could cause power loss. NHTSA number not captured. — [InsideEVs](https://insideevs.com/news/670550/gmc-hummer-ev-cadillac-lyriq-recall-power-loss/)

**Tesla**
- 24V-832, 2024 Cybertruck: a drive inverter fault may cause loss of drive power. Remedy is inverter replacement; owner letters were mailed Jan 4, 2025. — [Justia 24V-832](https://auto-recalls.justia.com/tesla/cybertruck/2024/24v832000)
- October 2025: 12,963 2025 Model 3 / 2026 Model Y recalled for a battery-pack component defect that can cause sudden loss of drive power. NHTSA number not captured. — [Claims Journal](https://www.claimsjournal.com/news/national/2025/10/23/333665.htm)
- No NHTSA investigation into Tesla drive-power loss was found. The related 2023 Model 3/Y steering-loss probe (upgraded to EA; 334,569 vehicles) concerns steering, not propulsion. — [CBS News](https://www.cbsnews.com/news/tesla-steering-nhtsa-safety-probe-fifth-investigation); [Insurance Journal](https://www.insurancejournal.com/news/national/2024/02/02/759213.htm)

**Rivian**
- 25V-537 (2025, about 23 R1S/R1T): an improperly tightened ground connection can cause loss of drive power. Remedy is to inspect/repair the ground strap or replace the HV pack. — [NHTSA 25V-537 quarterly report](https://static.nhtsa.gov/odi/rcl/2025/RCLQRT-25V537-7172.pdf); [Yahoo Autos](https://autos.yahoo.com/articles/rivian-recalls-tiny-batch-r1s-183000639.html)
- KBB reports an earlier Rivian R1S/R1T power-loss recall; details not read. — [KBB](https://www.kbb.com/car-news/rivian-recalls-r1s-r1t-over-power-loss)

**Lucid**
- 24V-497 (reported July 1, 2024): 5,251 2022-2023 Air. HV-interlock software can open the HV contactors while driving after a hardware communication fault. Fixed by an OTA update released June 24, 2024. — [AutoSoftToday](https://autosofttoday.com/recalls/2024-24v497000-software-error-may-cause-a-loss-of-drive-power)

**Fisker Ocean**
- 24V-404 (June 2024): MCU/VCU software can put the vehicle into a protective mode without warning, cutting drive power. Fixed by OTA. NHTSA's report says 6,864 vehicles; Fox Business says 7,545 (2023-2024 Ocean). — [NHTSA 24V-404 report](https://static.nhtsa.gov/odi/rcl/2024/RCLRPT-24V404-4629.PDF); [Fox Business](https://foxbusiness.com/markets/fisker-recalling-7500-suvs-us-citing-issue-water-pump)
- 24V-499: a communication fault with the cabin electric water pump can make the HV battery management system limit battery power to 8.5 kW (limp mode). — [NHTSA 24V-499](https://static.nhtsa.gov/odi/rcl/2024/RCAK-24V499-3990.pdf); [Justia](https://auto-recalls.justia.com/fisker/ocean/2024/24v499000)
- Fisker ODI probes (PE24-001 braking; rollaway, closed after recall; AEB) are not drive-power investigations. — [NHTSA PE24001](https://static.nhtsa.gov/odi/inv/2024/INIM-PE24001-10306.pdf); [Carscoops](https://www.carscoops.com/2024/12/nhtsa-closes-fisker-investigation-after-rollaway-recall-issued/)

**Others**
- BMW i4/i5/i7/iX (2022-2025; about 70,852): drive-motor software can misread a double-isolation condition and shut the HV system down for about 15-20 s. Fixed by OTA. — [Carscoops, Jun 2025](https://www.carscoops.com/2025/06/70000-bmw-evs-could-lose-power-will-driving/)
- Mercedes EQS/EQE (2023-2025; 14,912): BMS software memory overload can shut down the HV battery. — [Green Car Reports](https://www.greencarreports.com/news/1143376_mercedes-recalls-nearly-15-000-evs-for-software-issue)
- Nissan Ariya (2023; 9,813): a software defect can shut down the EV system. Separately, 1,188 vehicles previously recalled for an inverter issue need a dealer software fix. — [S&P Global AutoTechInsight](https://autotechinsight.spglobal.com/news/5272602/nissan-recalls-9813-ariya-evs-due-to-software-defect-leading-to-loss-of-drive-power); [Green Car Reports](https://www.greencarreports.com/news/1144024_2023-nissan-ariya-recalled-due-to-potential-loss-of-drive-power)

**Complaint counts**
- A third-party tracker reports ICCU-related NHTSA complaints from 2023 through October 2026: 879 Hyundai, 310 Kia, 25 Genesis. This is an aggregator, not NHTSA. — [SettlementInsight](https://settlementinsight.com/research/hyundai-kia-iccu-failure-nhtsa-complaints)
- An aggregator reports about 170 ICCU complaints for the 2024 Ioniq 5 alone. — [AutoTechLedger](https://autotechledger.com/articles/hyundai-ioniq-5-2024-iccu-complaints-recall-24v868-2026-06-16) **[aggregator]**
- Mach-E RQ23-004 was opened on 12 complaints. — [TechCrunch](https://techcrunch.com/2023/08/22/more-complaints-prompt-nhtsa-probe-of-ford-2022-mach-e-recall)

### Inferences
- EV power-loss defects fall into three groups, and each has a different data signature:
  1. **12V supply failure** (Hyundai/Kia/Genesis ICCU, VW ID.4/Q4 OBC/DC-DC): drive power fades over time as the 12V battery runs down.
  2. **HV path opening** (Ford Mach-E/Lightning HVBJB/contactor, Lucid HV interlock, GM drive-unit wiring, Rivian ground strap, Tesla Cybertruck inverter): propulsion is lost abruptly while the 12V system stays alive ("Stop Safely Now").
  3. **Software protective mode** (Fisker, BMW, Mercedes, Nissan, Mach-E BECM): sudden derate or shutdown, sometimes temporary (BMW 15-20 s).
- Repeated "recall of a recall" patterns (ICCU 24V-204 to 24V-868; Kia 24V-200 to 24V-867; Mach-E 22V-412 to RQ23-004 to 23S56/25S14; Lightning 24V-144 to 25V-272) suggest a completed recall does not mean the vehicle is safe. A detection tool should not suppress monitoring on recall-remedied VINs.

### Gaps
- Full Part 573 texts for most campaigns could not be read (static.nhtsa.gov blocked in this session). This includes exact populations for 24V-868 (Hyundai/Genesis split), PE23011/PE23012 complaint counts, and populations for PE23012, Tesla Oct-2025, the GM 24V-320 claim, the Mach-E BECM recall and the 2025 Lightning software recall.
- The brief's example numbers (22V-114, 24V-051, 24V-205, 24V-924) were not found. Treat them as unconfirmed.
- No reliable source found for a Chevy Bolt power-loss recall (Bolt recalls were fire-related), Polestar, Kia EV9 (recall), Hyundai Ioniq 9, Honda Prologue / Acura ZDX (Ultium-based), Equinox EV, or 2025-2026 NHTSA investigations specific to EV power loss. Absence of a search hit is not proof none exist.

## 2. What happens to the 12V system in these failures, and would a 12V voltage trace show it coming?

### Takeaway
For the ICCU (Hyundai/Kia/Genesis) and VW ID.4/Q4 OBC failures, the 12V battery stops being charged. The car then runs on the 12V battery until it discharges and motive power "progressively" drops, so a 12V trace should show the loss of DC-DC charging (voltage falling from about 13.5-14.5V charging level toward about 12.x V and lower) before shutdown. For HV-side failures (contactor/HVBJB, interlock, inverter), the 12V system stays alive and gives no warning. Those need HV-side or vehicle-state data.

### Cited Findings
- ICCU failure: a transistor (FET) in the LDC (low-voltage DC-DC converter) fails and blows the fuse feeding the 12V battery, so the 12V battery is no longer charged. — [PE23011 resume excerpt](https://static.nhtsa.gov/odi/inv/2023/INRD-PE23011-10554.pdf); [InsideEVs](https://insideevs.com/features/752768/hyundai-kia-genesis-iccu-failure/)
- Kia's Part 573 wording: the 12V battery "can then discharge while driving and progressively reduce motive power." — [NHTSA 24V-200](https://static.nhtsa.gov/odi/rcl/2024/RCRIT-24V200-1254.pdf)
- Driver warning on E-GMP cars is a "Power Limited" message on the cluster. — [InsideEVs](https://insideevs.com/news/752768/hyundai-kia-genesis-iccu-failure/)
- **[UNVERIFIED]** A fail-safe reportedly gives about 22-45 minutes of driving after the initial fault. — [PE23011 (search summary)](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf)
- Recall-stated root causes include "overvoltage induced at the start and end of the 12V battery charging cycle" and thermal loading during charging/driving. — [NHTSA 24V-868](https://static.nhtsa.gov/odi/rcl/2024/RCRIT-24V868-2367.pdf)
- VW ID.4 25V-125: the on-board charger "can stop charging the 12-volt battery," leading to loss of drive power. — [Justia 25V-125](https://auto-recalls.justia.com/volkswagen/id-4/2024/25v125000)
- Mach-E HVBJB/contactor failure: "Stop Safely Now" and loss of drive power, while the 12V-powered systems (power brakes, steering, lights) are retained. — [MachEClub 23S56 text](https://www.macheclub.com/threads/recall-information-high-voltage-battery-junction-box-23s56.6180/)
- Mach-E: below 8.4V on the 12V battery, the vehicle stops supplying power after shutoff (e-latch issue). This shows OEMs use specific 12V thresholds in their logic. — [Ford/NHTSA search summary; see 25V-404 doc](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V404-6081.pdf) **[UNVERIFIED detail]**
- A separate Ioniq 5 12V drain (parked, not driving) was traced to third-party Bluelink apps polling too often. It is a confounder for 12V-based detection. — [InsideEVs](https://insideevs.com/news/658984/hyundai-finds-causes-for-ioniq-5-12v-battery-drain-reveals-fixes/about:blank)
- Owner community advice suggests adding a 12V battery monitor after the ICCU recall work (informal). — [search result summary; Autopian comments](https://www.theautopian.com/why-everyones-favorite-electric-car-keeps-stranding-its-owners/comment-page-2) **[informal]**

### Inferences
- Detection heuristic for 12V-supply failures: while the vehicle is in READY/drive (speed > 0), the 12V/control-module voltage should sit at the DC-DC charging level (typically about 13-14.5V). A sustained drop to resting-battery level (about 12.0-12.8V) while driving, followed by a steady decline, strongly indicates DC-DC/ICCU/OBC failure. These voltage numbers are general automotive norms, not from the recall documents. Because the fail-safe reportedly allows tens of minutes, there is a real warning window.
- A "shutdown" on an EV without RPM can be inferred from: vehicle speed > 0 then a deceleration profile without brake input; 12V/control-module voltage behavior; loss of ECU responses on the bus (modules going silent); and, where accessible, HV contactor state, HV pack current dropping to about 0, motor speed/torque dropping to 0, or a "ready"/drive-enable flag clearing. Most of these signals other than speed/voltage are manufacturer-specific.
- HV-path failures (contactor, HVBJB, interlock, inverter) will NOT show up in a 12V trace in advance. The tell is abrupt: HV current/voltage collapse, drive motor torque goes to 0, and DTCs from the BECM/inverter.

### Gaps
- No source found giving actual 12V voltage traces/logs from an ICCU or OBC failure event, or the exact voltage at which E-GMP fail-safe triggers.
- No source confirmed how many minutes elapse between ICCU fuse failure and full loss of motive power (only the unverified 22-45 min summary).

## 3. Do EVs expose standard OBD-II data (SAE J1979 PIDs like vehicle speed, control module voltage)? What is standard vs. manufacturer-specific?

### Takeaway
The legacy OBD-II mandate (J1979 Mode 01 PIDs) exists for emissions inspection, so BEVs historically had no clear obligation to support it. Support varies by OEM, and most EV-relevant data (12V DC-DC status, HV SOC, contactor state, motor speed/torque) is manufacturer-specific (Mode 22/UDS DIDs). California's ACC II rule (13 CCR 1962.5) changes this. It requires standardized ZEV diagnostics per SAE J1979-3 ("ZEVonUDS," UDS on CAN via the J1962 connector) on at least 40% of a manufacturer's MY2026 ZEVs and 100% of MY2027+.

### Cited Findings
- North American vehicles must support a subset of J1979 PIDs, "primarily for state mandated emissions inspections." Manufacturers may define their own PIDs. For example, HEV traction battery voltage is typically reported through a manufacturer-defined mode. — [Wikipedia: OBD-II PIDs](https://en.wikipedia.org/wiki/OBD-II_PIDs)
- Standard PID 0x42 = "Control module voltage," 2 bytes, 0-65.535 V, formula ((A*256)+B)/1000. Vehicle speed is PID 0x0D (standard Mode 01). — [Wikipedia: OBD-II PIDs](https://en.wikipedia.org/wiki/OBD-II_PIDs); [CSS Electronics PID table](https://www.csselectronics.com/pages/obd2-pid-table-on-board-diagnostics-j1979)
- SAE J1979-3 (ZEVonUDS) defines OBD for zero-emission vehicle propulsion content using UDS services. — [Softing white paper 2026](https://automotive.softing.com/fileadmin/sof-files/img/ae/fachartikel/2026/OEM126EN_Softing_2_0.pdf)
- 13 CCR 1962.5 requires at least 40% of a manufacturer's 2026 MY ZEVs and 100% of 2027+ MY ZEVs to meet data-standardization requirements. Vehicles use SAE J1962 connector and UDS on CAN (or UDS on IP) per SAE J1979-3 (draft June 20, 2022 referenced). — [Justia, 13 CCR 1962.5](https://regulations.justia.com/states/california/title-13/division-3/chapter-1/article-2/section-1962-5); [CARB ACC II final reg order 1962.5](https://ww2.arb.ca.gov/sites/default/files/barcu/regact/2022/accii/2acciifro1962.5.pdf)
- OEM DTCs are the diagnostic hooks for the known defects, for example Hyundai P1A9096 (DC/DC converter input voltage sensor fault) and Kia P2E9092 (battery charger fault, per TSB SA639). Kia's code was seen only in a search summary. — [PE23011](https://static.nhtsa.gov/odi/inv/2023/INCLA-PE23011-18973.pdf); [Kia TSB MC-11026822](https://static.nhtsa.gov/odi/tsbs/2025/MC-11026822-0001.pdf)

### Inferences
- For MY2022-2025 EVs, a generic J1979 Mode 01 reader may get speed and control-module voltage on some makes and nothing on others. A tool needs per-OEM Mode 22/UDS DID maps (e.g., community-maintained PID sets for Hyundai/Kia E-GMP, Ford, VW MEB) to read 12V/DC-DC, HV, and drive-state data. Tesla is widely known not to offer standard OBD on a J1962 port. That claim was not verified in this research.
- MY2026+ California-certified ZEVs (and states adopting ACC II) should increasingly offer standardized J1979-3 data. The required signal list in 1962.5(c)(4) was not retrieved, so whether it includes 12V voltage, HV contactor state or drive-ready status is unknown.
- Mode 03/07 DTC reads (or UDS 0x19) via standard tools may surface P-codes like P1A9096, but these are manufacturer-specific codes, so meaning requires OEM lookup.

### Gaps
- No authoritative source found that lists which J1979 Mode 01 PIDs any specific 2022-2025 BEV supports, or states that BEVs are exempt from the federal OBD-II requirement. (The exemption follows logically from OBD being an emissions rule but was not sourced.)
- The J1979-3 / 1962.5(c)(4) required data list and whether ACC II's ZEV OBD provisions are currently enforced (given 2025 federal actions on California waivers) were not verified.

## 4. Evidence of dealers finding no codes / could not duplicate

### Takeaway
Direct, well-sourced evidence of "no codes / could not duplicate" for EV power-loss events was not found. The closest evidence: Hyundai's own recall procedure treats "no P1A9096 stored" as grounds for software-only treatment, and repaired vehicles kept failing. That combination is consistent with (but does not prove) faults that are not caught at the dealer.

### Cited Findings
- 24V-204 procedure: "DTC Check (NO P1A9096) and ICCU Software Update" versus "DTC Check (YES P1A9096), ICCU & Fuse Replacement." — [Justia 24V-204](https://auto-recalls.justia.com/hyundai/ioniq-5/2022/24v204000)
- Vehicles repaired under 24V-204 continued to experience ICCU failures, prompting 24V-868. — [CarComplaints](https://m.carcomplaints.com/news/2024/hyundai-iccu-failures-recall.shtml); [Autobody News](https://www.autobodynews.com/news/hyundai-issues-second-recall-due-to-iccu-failures-affecting-charging-drive-power)
- Mach-E RQ23-004 opened on 12 complaints from vehicles that already had the recall remedy, including a failure 2 days after the software update. — [TechCrunch](https://techcrunch.com/2023/08/22/more-complaints-prompt-nhtsa-probe-of-ford-2022-mach-e-recall)
- Class action alleges vehicles with repeated ICCU/12V replacements still failing. — [BusinessWire](https://www.businesswire.com/news/home/20260924584862/en/Hagens-Berman-Hyundai-Kia-and-Genesis-EV-Owners-Sue-Over-Twice-Recalled-ICCU-Linked-to-Drained-12-Volt-Batteries-and-Loss-of-Vehicle-Power)
- Some cars showed DTC P1B77 after an ICCU fuse replacement (Hyundai 12V-drain findings). — [InsideEVs](https://insideevs.com/news/658984/hyundai-finds-causes-for-ioniq-5-12v-battery-drain-reveals-fixes/about:blank)

### Inferences
- A tool that records 12V voltage, speed and DTC snapshots at the moment of the event would give owners evidence that a dealer may otherwise not reproduce. This matters most for intermittent software-limp modes (Fisker, BMW 15-20 s shutdowns) that may leave only transient or cleared codes.

### Gaps
- No NHTSA complaint text or news report was directly retrieved quoting "could not duplicate"/"no codes found" for an EV power loss. Searching NHTSA complaint narratives (api.nhtsa.gov complaints by make/model) would be the way to fill this, but it was not reachable in this session.
