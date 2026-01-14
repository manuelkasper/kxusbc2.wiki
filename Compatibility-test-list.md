Feel free to edit this list and add your test results.

In the list below, the columns have the following meanings:

* PD: KXUSBC2 was able to complete Power Delivery negotiation (ending with PS_RDY)
* QC/HVDCP: For USB-A sources: KXUSBC2 was able to request a higher voltage (e.g. 9 or 12 V) using QC 2.0/3.0 (also referred to as HVDCP)
* BC1.2: For USB-A or non-PD USB-C sources: KXUSBC2 was able to charge at 5 V / 1.5 A or more

The KXUSBC2 performs QC/HVDCP negotiation only when acting as a sink. When acting as a source, it only does PD or BC1.2.

## Sinks

| Device | PD | QC/HVDCP | BC1.2 | Comments |
|:----|:---:|:---:|:---:|:---|
| iPhone 15 Pro | ✅ ||| Role swap OK
| iPad Pro 12.9" 5th Gen | ✅ ||| Role swap OK
| Samsung Galaxy S23 | ✅
| Witrn 12 V PD trigger cable | ✅ ||| doesn't reply to GetSinkCaps
| Google pixel 9 | ✅ ||| Role swap OK
| Samsung A55 | ✅ ||| Role swap works every 2 - 3 tries
| Nothing Phone 3 | ✅ ||| 


## Sources

| Device | PD | QC/HVDCP | BC1.2 | Comments |
|:----|:---:|:---:|:---:|:---|
| Anker PowerPort III Nano| ✅
| Anker 521 (Nano Pro) | ✅
| Apple 61 W USB-C adapter (A1718) | ✅
| Joyroom JR-CL21 | ✅ | ✅ || Car adapter with USB-A and C
| Nitecore Summit 20000 | ✅ | ✅
| Nitecore NB10000 | ❌ | ❌ | ✅ | Power bank has buggy firmware, see https://github.com/manuelkasper/kxusbc2/issues/23
| Promate PowerDrive 230 | ✅ | ✅ || Car adapter with USB-A and C
| sbs TECRTCUSBQCH3 | ❌ | ✅ || Car adapter with USB-A and C, no PD negotiation, also not with other sinks like iPhone
| VW ID.Buzz | ✅ ||| USB-C sockets in car
| Google power adaptor G70KK 30W  | ✅ | ✅
| Samsung Travel adaptor EPTA800 25W  | ✅ | ✅
| Sony Charger UCH12 16W  | ✅ 
| Adria Campervan USB-C+PD | ✅ | ✅ || Plate with USB-A and C
| Fiat Ducato 2025 | ✅ ||| USB-C sockets in van
| Goal Zero Yeti 1500X | ✅ | ✅ || 15 V from PD port, 12 V from QC port. No role swap.
| Powerwerx Panel Mount 75W Charger | ✅ | ✅ || 15 V PD from USB-C port, 12 V QC from USB-A
