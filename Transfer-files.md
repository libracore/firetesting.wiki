Transfer files are used to exchange data between labs, e.g. for ring trials.

## File definition
* Format: csv with tab or comma as separator, ASCII encoded
* 17 columns of data, first row contains column headers

| Column	| Column Heading Text |
| ------------- | ------------------- |
|1	|General Information|
|2	|[Empty]|
|3	|time (s)|
|4	|Gas MFM (mg/s)|
|5	|DPT (Pa)|
|6	|Transmission (%)|
|7	|O2 (%)|
|8	|CO2 (%)|
|9	|Amb T (K)|
|10	|T_Duct1 (K)|
|11	|T_Duct2 (K)|
|12	|T_Duct3 (K)|
|13	|CO (%)|
|14	|APT (kPa)|
|15	|Air MFM (mg/s)|
|16	|PDM (-)|
|17	|PDC (-)|

* second row blank
* general information section

| Row | Column 1	| Column 2 (Example) |
|-----|-----------------|--------------------|
|1	|General information	|
|2	|	|
|3	|Test	|
|4	|Standard used	|EN 50399 / EN 50399-B1|
|5	|	|
|6	|Date of test	|16/04/2015
|7	|	|
|8	|Product	|
|9	|Product Identification	|Demo Cable
|10	|Specimen number	|
|11	|E' (MJ/m³)	|17.2
|12	|Sponsor	|Sponsor of test
|13	|Date of arrival	|14/04/2015
|14	|Manufacturer	|Manufacture of cable
|15	|Cable diameter (mm)	|2.4
|16	|NMV (l/m)	|0.76
|17	|Largest conductor size (mm²)	|1
|18	|Total number of cables	|55
|19	|Number of layers	|1
|20	|Number of burners	|1
|21	|Mounting	|touching
|22	|Backing board on ladder? {Y/N}	|Yes
|23	|Backing board	|Supalux
|24	|Flame application time (s)	|1200
|25	|	|
|26	|Specifications: |apparatus	
|27	|Flow profile kt (-)	|0.86
|28	|Probe constant kp (-)	|1.08
|29	|Duct diameter (m)	|0.4
|30	|O2 calibration delay time (s)	|24
|31	|CO2 calibration delay time (s)	|30
|32	|CO calibration delay time (s)	|30
|33	|	|
|34	|Laboratory	|
|35	|Laboratory name	|Lab name
|36	|Operator	|Operator
|37	|Filename	|C:\CAB_SOFT\DATA\CS_Demo.csv
|38	|Report identification	|Report name
|39	|	|
|40	|	|
|41	|Pre-test conditions	|
|42	|Barometric pressure (Pa)	|101000
|43	|Relative humidity (%)	|50
|44	|Ambient temperature (°C)	|23
|45	|	|
|46	|	|
|47	|	|
|48	|	|
|49	|	|
|50	|	|
|51	|	|
|52	|Conditioning	|
|53	|Conditioned? {Y/N}	|No
|54	|Conditioning temperature (°C)	|23
|55	|Conditioning RH (%)	|50
|56	|{Constant mass/fixed period}	|Fixed period
|57	|Time interval (hours)	|
|58	|Mass 1 (g)	|
|59	|Mass 2 (g)	|
|60	|	|
|61	|Comments	|
|62	|Pre-test comments	|Comments entered before test
|63	|After-test comments	|After-test comments will be printed here
|64	|FDP flaming <= 10s {Y/N}	|No
|65	|FDP flaming > 10s {Y/N}	|No
|66	|Falling of specimen parts {Y/N}	|Yes
|67	|Smoke not entering hood {Y/N}	|No
|68	|Damage length (m)	|0.4
|69	|	|
|70	|	|
|71	|	|
|72	|	|
|73	|	|
|74	|	|
|75	|	|
|76	|HRR level (kW)	|30

* column vector definition

|Test Data Vector	|Description |
|-----------------------|------------|
|3	|Time (s) {at 3 second intervals}
|4	|Gas mass flow meter (mg/s)
|5	|Differential pressure transducer (Pa)
|6	|Transmission (%) {smoke system}
|7	|Concentration of oxygen (%)
|8	|Concentration of carbon dioxide (%)
|9	|Ambient temperature (T0) (K)
|10	|Measuring section temperature 1 (T1) (K)
|11	|Measuring section temperature 2 (T2) (K)
|12	|Measuring section temperature 3 (T3) (K)
|13	|Concentration of carbon monoxide (%)
|14	|Ambient pressure (kPa)
|15	|Air mass flow meter (mg/s)
|16	|Main photodiode (-) [for laser smoke systems]
|17	|Compensating photodiode (-) [for laser smoke systems]
