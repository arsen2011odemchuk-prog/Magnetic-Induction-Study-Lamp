8.# MAGNETIC INDUCTION STUDY LAMP

## PROJECT OVERVIEW

The **Magnetic Induction Study Lamp** is a physics-based lighting system that converts **mechanical motion into stored electrical energy** using magnets and copper coils. The system operates without microcontrollers or programmable electronics. Electricity is generated purely through electromagnetic induction, converted to DC, stored, and then used to power a high-efficiency LED array.

This project demonstrates:

- Electromagnetic induction
- Energy conversion principles
- Energy storage systems
- Practical physics applications
- Motion-based electricity generation

The system is designed to be portable, interactive, educational, and buildable within a £50 budget.

---

## WORKING PRINCIPLE

The lamp operates through the following energy conversion stages:

MECHANICAL MOTION → MAGNETIC FLUX CHANGE → AC ELECTRICITY → DC CONVERSION → ENERGY STORAGE → LED ILLUMINATION

The system relies on Faraday’s Law of Electromagnetic Induction:

V = -N (dΦ / dt)

Where:
- N = number of coil turns
- dΦ/dt = rate of change of magnetic flux

A moving magnet creates changing magnetic flux through the coil, inducing voltage. That voltage is rectified, stored, and used to power LEDs.

---

## HOW IT WORKS

### 1. MAGNET ROTOR / MOTION SYSTEM

A strong neodymium magnet is mounted on a sliding rod or rotating wheel. When moved manually, it creates changing magnetic flux through the copper coil.

ENERGY PER MOTION CYCLE:
- Estimated mechanical input: 5–10 J
- Electrical conversion efficiency: 5–10%
- Electrical output per cycle: 0.5–1 J usable energy

PRODUCTIVITY:
- 20 motion cycles = 10–20 J stored
- 60 motion cycles = 30–60 J stored

Repeated motion increases stored energy.

---

### 2. COPPER INDUCTION COIL

The coil consists of 800–1200 turns of insulated copper wire (22–26 AWG).

OUTPUT ESTIMATES:
- Voltage per moderate motion: 5–15V AC peak
- Current output: 50–200 mA (short pulses)
- Energy per cycle: 0.5–2 J

EFFICIENCY:
- Induction efficiency: 85–90%
- Higher turn count increases voltage
- Faster magnet motion increases dΦ/dt

---

### 3. BRIDGE RECTIFIER

The rectifier converts alternating current into direct current.

FUNCTION:
- AC input from coil
- DC output for storage

EFFICIENCY:
- 80–90%
- Small voltage drop across diodes (~1.2V total)

After rectification:
- Usable DC voltage: ~4–12V depending on motion speed

---

### 4. ENERGY STORAGE UNIT

Energy is stored in:

Option A: High-capacitance capacitor  
Option B: Small rechargeable battery

CAPACITOR CALCULATION:

E = 1/2 C V²

If:
C = 4700 µF
V = 10V

E = 0.5 × 0.0047 × 100  
E = 0.235 J per charge cycle

With repeated charging:
20 cycles ≈ 4–6 J stored  
60 cycles ≈ 12–18 J stored  

Rechargeable battery option allows higher accumulation.

---

### 5. LED ARRAY (ROOM ILLUMINATION)

High-efficiency white LEDs are arranged in an array.

Typical LED:
- 3V forward voltage
- 20–30mA current
- 0.06–0.1W per LED

ROOM LIGHTING TARGET:
- 10–15 LEDs
- Total power draw: 1–1.5W

ENERGY REQUIREMENT:
To run 1W for 5 minutes:

1W × 300s = 300J required

This means:
- Sustained motion or larger storage improves illumination time
- Continuous movement allows near-continuous lighting

---

## SYSTEM DIAGRAM DESCRIPTION

The diagram is organized from left to right, representing energy flow.

LEFT SIDE – MECHANICAL INPUT:
- Magnet mounted on sliding rod or rotating rotor
- Arrows indicate direction of movement
- Labeled: "Mechanical Energy Input"

CENTER-LEFT – INDUCTION ZONE:
- Copper coil shown as multiple tight windings
- Magnetic field lines drawn around magnet
- Labeled: "Changing Magnetic Flux (ΔΦ)"
- Arrow labeled: "Induced AC Voltage"

CENTER – RECTIFIER:
- Bridge rectifier block
- Input labeled: "AC Input"
- Output labeled: "DC Output"
- Arrow labeled: "AC to DC Conversion (80–90% Efficiency)"

CENTER-RIGHT – STORAGE:
- Capacitor or battery symbol
- Labeled: "Energy Storage (E = 1/2 CV²)"
- Voltage accumulation indicator

RIGHT SIDE – LIGHT OUTPUT:
- LED array
- Labeled: "Room Illumination"
- 3–5V per LED
- 20–30mA each

BOTTOM FLOW LABEL:

MECHANICAL → MAGNETIC → ELECTRICAL → STORED ENERGY → LIGHT OUTPUT

---

## ENERGY PRODUCTIVITY SUMMARY

| Stage | Energy Per Cycle | Efficiency | Notes |
|--------|------------------|------------|-------|
| Magnet Motion | 5–10 J input | 100% mechanical | Manual input |
| Induction Output | 0.5–2 J | 5–10% | Depends on speed |
| Rectified DC | 0.4–1.8 J | 80–90% | After diode loss |
| Stored Energy | 0.2–1 J | Accumulative | Depends on capacitor |
| LED Output | 1W target | 85–90% LED efficiency | Room lighting |

---

## PRODUCTIVITY ESTIMATION

10 Motion Cycles:
- 5–10 J stored
- 30–60 seconds of LED lighting

30 Motion Cycles:
- 15–30 J stored
- 2–3 minutes of lighting

60 Motion Cycles:
- 30–60 J stored
- 5–6 minutes of lighting

Continuous motion:
- Sustained light output
- Near-continuous room illumination possible

---

## BUILD TIME ESTIMATION

Coil Winding: 2–3 hours  
Frame Construction: 1–2 hours  
Electrical Assembly: 1–2 hours  
Testing & Adjustment: 1 hour  

TOTAL ESTIMATED BUILD TIME:
6–8 hours

---

## BILL OF MATERIALS (TARGET ~£146.45)

| Component | Estimated Cost (£) |link|
|------------|-------------------|----|
| 10 pieces 20x5 mm disc neodymium magnets N52  Very strong magnets Super magnet Pinboard magnet Permanent magnet Whiteboard magnet Crafts Magnet Small planning & Notice board magnets | 20 |[amazon](https://www.amazon.co.uk/Magnet-Expert-thick-Performance-Neodymium/dp/B00GFMQ5OM/ref=sr_1_21?crid=3BWBSSSSI0D75&dib=eyJ2IjoiMSJ9.Jgdm7TTy4gTXnsS_hWqT4GbJ7tvbl9RDDsemGy02dRki7entg3pFAX0jHnr8D040YQ8wLcMlennpniKuYVEjzpSr0ofy28ApXSYGs2FqodDD6P37DZWKlHcEUln83elzTlvqQfeviCsQM90f8jisb3vdZkB63sqtpa7jpvBjaiHjH1IddV815g_UYRMmqkJb7MPbXNagRxNghZVr0s836Dn2YsJ58mVimEKI0EBbLM5CuXbigaynz09ZocEneHOjdhx_DxtQAWJq2wD5mu59UL-u4OL-urqBa_uD5J5RzuM.kViHiTLfYIAqeYjml3PQIOCBbXydhdblxNUu-5L-QEU&dib_tag=se&keywords=Neodymium%2BDisc%2BMagnets%2BN52%2B20x5mm%2B6x&qid=1771016628&sprefix=neodymium%2Bdisc%2Bmagnets%2Bn52%2B20x5mm%2B6x%2Caps%2C100&sr=8-21&th=1)|
| sourcing map 0.3mm Magnet Wire 492ft(150m) Enameled Copper Wire Enameled Magnet Winding Wire Coil 100g 155C for Transformers Inductors| 12.99 |[amazon](https://www.amazon.co.uk/sourcing-map-Enameled-Transformers-Inductors/dp/B0CYP6WRRX/ref=sr_1_2?crid=1AC7OYIKZLCTC&dib=eyJ2IjoiMSJ9.pdwWUKdif9KtF68s1pB0z6M0_kipiUOfub8awY8UVG0r-3fsCZh8zYRtml9yHRPPqCpsWXowUCCdFESNCFuBkzKkUgqHs4k9aZl4G5z4PZUbRuzJ8_98JhhvhflGxnQhhDKODSWXZHMTgKPTim9Uq1bWNSudcVfMBLJm2GPuRZA3lEvgz6TgS1i0MBM2k1xgPW6h1vz7Wk3ATGXE9ccF7P4noMopvoIgJ6TZ9LVPbxhZUUNivKCzy0GcJY1ewO-2rxryEirwGetZ9c7h03ENnhsbsNldEiZSGwLNEZEoXdk.glztRcSYLfdfZgmhLgYPiAM05Tlw97xp57j18FoLQ8Q&dib_tag=se&keywords=Enameled%2BCopper%2BWire%2B22AWG%2B150m&qid=1771016712&sprefix=enameled%2Bcopper%2Bwire%2B22awg%2B150m%2Caps%2C118&sr=8-2&th=1)|
| uxcell Clear Rigid Acrylic Pipe 21mm(13/16") ID x 25mm(1") OD x 305mm(12") Round Tube Tubing| 14.95 |[amazon](https://www.amazon.co.uk/uxcell-Clear-Rigid-Acrylic-Tubing/dp/B08ZM5BCQJ?th=1)|
| OFFCUP Stainless Steel Round Rods, 2pcs Round Steel Metal Rods, 5mm x 250mm Round Steel Rod High Speed Steel Bar Stock for Shaft Gear Drill Lathes Boring Machine Turning Miniature DIY Craft| 8–12 |[amazon]()|
| LED Array | 4.99|[amazon](https://www.amazon.co.uk/OFFCUP-Stainless-8mm-200mm-Miniature/dp/B0DFQ14F68/ref=sr_1_1?crid=3FNOHOHC8M9ET&dib=eyJ2IjoiMSJ9.FVn6eWGbpA11SvncELmsTSmi3_gM52aNdOJ__7AYHp1ZKv-tC_L1NeDaBVFPTMYoJ3lzOntByazMkkr3115KaFgFH6v6T2PFgngrgx_dLO4E8X_iJC7gyLKGUElRWIktIGn9sfy6wxAEY1E0VrYKUw0QgcCGiBcccyVb7sWYKJnpBSsCOV1Kzme1wCP-au0PyLFPdIZSt4_pn10ntn37Di31dKSZC3R46PotBG6BWa0.1wW6-2baa2kJq_Aw-8q4A7NypZHPrzYjRwUBYWgS56Y&dib_tag=se&keywords=Stainless%2BSteel%2BGuide%2BRod%2BLength%3A%2B25–30cm%2BDiameter%3A%2B8mm&qid=1770944502&s=diy&sprefix=stainless%2Bsteel%2Bguide%2Brod%2Blength%2B25%2B30cm%2Bdiameter%2B8mm%2Cdiy%2C79&sr=1-1-catcorr&th=1)|
|sourcing map 2 Pack LMK8UU Linear Ball Bearings, 8mm Bore Square Flange Linear Ball Bearings Flange Motion Bushing with Double Side Rubber Seal ABEC3 for CNC, 3D Printer| 9.69 |[amazon](https://www.amazon.co.uk/sourcing-map-Bearings-Bushing-Printer/dp/B0G2BGNS5R/ref=sr_1_3_sspa?dib=eyJ2IjoiMSJ9.DyGGJLQQKxga3tdz6jpaZtGVH_0osvNO11hQwafVmU9oPZsUFlkfc4pUNMBnkd0pbygltRlPyUdHyAu9DCrf7Q7n4N0h9snvlejRCAuqJpII-wdYc0_7JAsrfCvU2E9Nrls1HQMTht1qu5sxlbxL-ZiXXun3E607FUxjzXt9lEQtkcWn9E0FNiHndFMUOd60EIOUH_lW24-AUdGc9XJd1o7Ut-pyC3kUSKxr6jr3vWCCY0fkLJsAebe_Oal6ipEPXJ3GvUdtA3l4CbY1jHMkveTr5lA35JENu3aIiBri9nI.AnrziC7TsZbAiT4GN5obibRcPUMeWbU9ypeBkeRsHi4&dib_tag=se&keywords=Linear%2BBearings&qid=1770944643&sr=8-3-spons&aref=yajqi5DWfa&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)|
|Bridge Rectifier 4A 100V|7.81|[amazon](https://www.amazon.co.uk/Diodes-Bridge-Rectifiers-RECTIFIER-KBL01-E4/dp/B01GBJSJEW/ref=sr_1_3?crid=IK0F5ZNZBJ2E&dib=eyJ2IjoiMSJ9.qRBXVHYJDfvbNex96TYcKgzbrbnXnQIh4T_f_v6M4_9tGaBudgMdTBtrgm8gV3NnocS23feCL3X880tovdbgYBlSfccJu1uFhygApHcqb-E1PJ_iIDeScERUSeaQGCQlhZOxL73bZmSbvqzD17xZGmmfxeP2hyw6zSTqTtRNztZVItTvEbIn8PVE3BSvP-Ze9xz66TKxtJY-N16YaXfu-0jIMotTMov5ZEAVnVoi3kpDE5O9JzveA3kxRuIJkQ_0wclrg-31uz7g5K5IwHuIULmDooL1Wizr3PKP7OHpMMk.F5C9vLa8AOSRYlgWko6QSKOQ0Run6PWDP-bZ2KoPeXU&dib_tag=se&keywords=Bridge+Rectifier+4A+100V&qid=1771016860&sprefix=bridge+rectifier+4a+100v%2Caps%2C108&sr=8-3)|
|sourcing map 4700uF 25V 16x25mm Electrolytic Capacitor, Radial Leads Aluminum Capacitors for TV, LCD Monitor, VCD, 10Pcs|7.69|[amazon](https://www.amazon.co.uk/sourcing-map-Electrolytic-Capacitor-Capacitors/dp/B0F7XDPWJK/ref=sr_1_4?crid=1UYM2GNY6QOFO&dib=eyJ2IjoiMSJ9.WL5xZmPb1y7bsFq_CUnvFJ-BgSQ_72QmN_XMAzGsSP1d4IP919NF-4Jwcu2P4Oyo24DiT1lX-wEuxUU1vwBmb2Q4X9Cj6EYCcs3L-sgkXU4EKu_EIwS1YJ27g7Lg5L75x3Wib9eBhSDbu0U6jpYNJ2wig6ZkTej4_emQnWvNpwd1jo4zYGofoqZSa7o0F27neZoc4DoeDgL-umZYRCb5mcfX3cBM8EFWyZT0zqwPUpCpgpk2OmnuRuM2S-i_nN1lyJ_RAqqHTaernIndwTsVO5Ft1OfuARL5a930cAbQCb8.HCae3dYR3WKJlWyjY7hlzSg9eVJttL11PeAaEcEEskU&dib_tag=se&keywords=Electrolytic%2BCapacitor%2B4700µF%2B25V&qid=1771017048&sprefix=electrolytic%2Bcapacitor%2B4700µf%2B25v%2Caps%2C104&sr=8-4&th=1)
|Toyvian 150w Boost Converter Dc-dc to Adjustable Voltage Charger Module for Power Supply|8.99|[amazon](https://www.amazon.co.uk/Toyvian-Converter-Voltage-Charger-Adjustable-Multi/dp/B0C8BWTM7H/ref=sr_1_19?crid=1VHKLCV0UOXOE&dib=eyJ2IjoiMSJ9.Yg6uZgicmDA5JYMvaFi2Oq4j2Wd1_FXnaK0ZIppUDU_SiIkImI40BxGynprWMr6CBq8nE3Gk1p3JgJIJNVKZxZznMA2mcuyhJ2pQcH4VBje-_m2uKr6AnOOiIgccBxs0c4Zmn_WXnbKTm9OSiaplYUuSrRj9yh3w0e6VUZevBaBp1acPILD432vdbrTZnwqqaCoA8A5WaXoywIBDQvUTup2MTLqORGw-Wuiaqp6DC00XkcsfPnu6b70Ntz1fVf9_4z6t2dp5wVq5_v6kmwHpLHyOybgweWkcAlv2GXUvzio.kJ-Ojhis8hSNofrvZozAVZfjYZnLIBf1sIMW6jNtsGg&dib_tag=se&keywords=DC-DC+Boost+Converter+150W+Adjustable&qid=1771017132&sprefix=dc-dc+boost+converter+150w+adjustable%2Caps%2C130&sr=8-19)
|High Power LED Chip 10W 9-12V LED COB Chip 20W 30W 50W 100W 30-36V Beads White Warm White for DIY LED Floodlight Spotlight,Warm White,9-12V 10W|9.28|[amazon](https://www.amazon.co.uk/LIGHBIB-Power-30-36V-Floodlight-Spotlight/dp/B0BWTSNGBP/ref=sr_1_5?crid=2ZRKBLBDI8T46&dib=eyJ2IjoiMSJ9.ARex9aqVcnhO6Hw9BXBQ2nJPcuMIf__79waDRsDZ9v5f35gJ-UIxwhEbY3HNXcdkeh2KjDYyL2xSgXCf_qZHcG_9YVpnJcoJ2TN1umWBWtoHQXRuYpTmkM3TEKcwMA5CKtaYhKdIaSAruFVdGC24nYPMN1VDugb4BOZKwOyCZp62RT6x-zg0npHUW1zAi2qFecuUbtc33ZugKpIfbJdFHOSkIP9pUUeq1vp5IphrqRyZDkKjhOdChy90ZhtdwRMWUbekRlAvC4k1kncMX6JHAtIGGFlqkU0kEj2DYCnEM-k.s4p0uuUfsGwZeycbIi7t5PbA3zojkaRUzehFI_BCx9U&dib_tag=se&keywords=10W%2BHigh%2BPower%2BLED%2B9-12V&qid=1771017299&sprefix=10w%2Bhigh%2Bpower%2Bled%2B9-12v%2Caps%2C95&sr=8-5&th=1)|
|Current/Voltage LED Driver Charging Module With Voltmeter Ammeter|7.99|[amazon](https://www.amazon.co.uk/Constant-Current-Voltage-Charging-Voltmeter/dp/B07XTGL86K/ref=sr_1_1_sspa?crid=18Y4U2E1NMZQP&dib=eyJ2IjoiMSJ9.82km9jER76HkEUgN6lrmWw-pGA23oKmJkfe_L59IlG5Hnuy8ms3gg7_aAWfXWYi7uyJFfOqCEeAQttPhQbqxwcCg-2y4FGXDa52ax8fhqXyiecxg7P0kGLk8iX9ljhS8HVefFy291w4fiY0Ea_ZPOU3lb50l13P3N6LADgR8JAEQOzFDVT67Y8acJR6O8iPSr_YhJB19uq6zMuO_voWjQWXAeTFjQDzWtDpPVax-hRYUGNTSd-YoP659-VtqhSwkhtMzVNdR7E35A0Y3s_29GTJlnvby2LtBvD66byGOwDM.SS9Auq42VmZH_ozpVeOmMYgD-BQ6RCPpk8Va0wXmRyk&dib_tag=se&keywords=Current+Limiting+Resistor+or+LED+Driver+Module&qid=1771014595&sprefix=current+limiting+resistor+or+led+driver+module%2Caps%2C144&sr=8-1-spons&aref=2VLrVb1eyB&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)|
|JOIKIT 2 Pack 12 Inch Round Wooden Plaque 1.8cm Thickness Unfinished Wood Circle Plaques Circular Wooden Plaques Base for Craft Home Decoration| 15.99|[amazon](https://www.amazon.co.uk/JOIKIT-Thickness-Unfinished-Circular-Decoration/dp/B0CNV8ZP9P/ref=sr_1_6?crid=HN0LPGDVB8WI&dib=eyJ2IjoiMSJ9.Bk23AKiKEdWduEvxLxYdcnILbL8vPiFu5pnS_KJdT3x7z9B6kxqllD_MNSdEOw-fXs-OdfarLWth2VlL-BS18_GO6iNxLjVhSMA15fayageFPnMAPXHdWsJW50vOPioTkMx4CMnxg1T4r5ksfIEdCa-xPwMtfWCGvaogIUSZrJUevjZdDF0VHGtznSA14IYf0u98QxszZ5vpWVTuJHNIo3SfBzyaF16pl7RXsytxb__XAHRzhDNZR4SY5lIoqyoTW1TtMYxUso1pK4c66textZEe42w6C2ALy33TkvyowiA.knbqByU2imWG2Yk8eB4L05DPOIrs15Zkj18pPYmu9R0&dib_tag=se&keywords=Wooden+or+MDF+Base+%2830cm+×+20cm%29&qid=1771014672&sprefix=wooden+or+mdf+base+30cm+20cm+%2Caps%2C94&sr=8-6)|
|TV Bracket Screws, 76PCS TV Mounting Screw Kit with M4 M5 M6 M8 Universal VESA Screws, Bolts, Spacers & Washers for Any Wall Mount or Stand – Perfect for Most Television Up to 80 Inch|8.69|[amazon](https://www.amazon.co.uk/Xyxu-Bracket-Mounting-Universal-Spacers/dp/B0F2TR1QMK/ref=sr_1_1_sspa?crid=2UXK9ZORGZF0Z&dib=eyJ2IjoiMSJ9.1WsY8E9oyc9yH3rZqSgMqWezUZRhwl6VCCHxJ7MRoUCcu-5CPrj7Sgt-tYzfJHMQhzffxk1qlS8-91h--W_1VB-l3RfCIYX2B_EeM7GAXsB_ZoL9cIXd0To9dTx3JSALXQuTgVZbjCPiAIRWODYWzkRX6l5OzEwFoHWmP4IvWjdjeV6mM9uuk4S_gl9RwtpNkURu-gniYwAQKBRflo-yNpr57ibjSBuqiPDHL0Usfxl9XTl7YRSjIBRCh2it5epeK6fAG1_QGzowcUZgx02fpBpPPKEpw1nZpJAvvix0q78.7uaKJ8MSYg8w62MuGGfo0pPy6NO2cnUcHFqddBcid90&dib_tag=se&keywords=Mounting+Brackets+and+Screws&qid=1770942779&s=industrial&sprefix=mounting+brackets+and+screws%2Cindustrial%2C81&sr=1-1-spons&aref=tKPEsE8xKH&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)|
| 22 AWG Gauge Electrical Wire - Extension Cable 2 Cord (5.5 Meter/18 Ft Red + 5.5 Meter/18 Ft Black) Low Voltage DC Wire Hookup Copper Stranded for Led Strip, Auto, Boat and Others, Brightfour |7.39| [amazon](https://www.amazon.co.uk/AWG-Gauge-Electrical-Wire-Brightfour/dp/B07FFTSM77/ref=sr_1_5?crid=1AZA2D4JAG25I&dib=eyJ2IjoiMSJ9.yCdbfh8w3MM9WmDirf53okltrFwpSC-PVxAKYFznovYHkuoXniZxHqq51QZe9USJUvVVTs4VTXETwreSPXcuI2GwwyFZIS94sHUfKzvwtAoZR4dVRMsMS-z7R3gWYhAzcvu66ADNU4W4Wetinqoq-kWFA4Gl1C7yP-z8mjeu5IUzEFyo-C1xA0-iETGXB28HAxkJeWDDMUJRIyzp2xoa3KtSpZ3fwlBPNG1uFEEVUl_k_UaQkT6XHTh1Qna1EN_R_pXZpfx3d0AyG4gbd4sq0lWygLhlaWo6ALQHosQ3fC8.l1Y__6GDt_bDd6ACnSl0IPcjo2jmGff8IHyFcLs6pLI&dib_tag=se&keywords=Electrical%2BWiring%2B(18–22%2BAWG)&qid=1771014760&sprefix=electrical%2Bwiring%2B18%2B22%2Bawg%2B%2Caps%2C117&sr=8-5&th=1)|

TOTAL ESTIMATED COST:
£146.45

---

## PROJECT OBJECTIVE

The Magnetic Induction Study Lamp demonstrates how mechanical motion can be converted into usable electrical energy and stored for practical lighting. It serves as both an educational physics tool and a functional lighting system.

It integrates:
- Motion-based generation
- Energy conversion
- Storage principles
- Room-level LED illumination
- Portable mechanical interaction

This project showcases practical electromagnetic induction in a structured, measurable, and scalable form.

