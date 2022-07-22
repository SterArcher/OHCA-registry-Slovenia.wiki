Here you can find explained how we gather data.

# What data do we collect in Slovenia

Data in Slovenia is collected through multiple systems, IT providers and database locations. An overview of data gathered can be seen bellow. This creates an opportunity for a software to gather it all in one place and make it usable for quality assurance and research. 

![data_flow_en](https://user-images.githubusercontent.com/42324122/160936152-6cb3873f-d992-4c0f-8fb2-0b7e58ae3ae3.png)

> Supplementary data protocol mentioned in the picture is an additional form made by our team to address missing data in Slovenian protocols that are necessary for Utstein 2015 protocol.

In Slovenia we have protocols that are required by [law](http://www.pisrs.si/Pis.web/pregledPredpisa?id=PRAV11992).

# Population data

Population data used for the script `population.py` which can be found [here](https://github.com/SterArcher/OHCA-registry-Slovenia/blob/e34b260647b19dd2d5c68324615c9c707df09460/data/Serving_population/population.py) is pulled from [Republic of Slovenia Statistical office](https://pxweb.stat.si/SiStat/en). 

We obtained a list of all Emergency Medical Services across the country and which regions they cover. At the same time we created a list of all regions, their area and their population. With this we created a list of the EMS, what area they cover and how big is the population being served which is an important part of Utstein protocol. 

This list will be updated automatically twice a year according to the changes in the Statistical Office.

# Data from dispatch service of Slovenia 

Variables

| **variable**         | **opis**                                                                                                                     | **Status DSZ**  | **opomba**                      | **ime v csv**                   |
|----------------------|------------------------------------------------------------------------------------------------------------------------------|-----------------|---------------------------------|---------------------------------|
| ID intervencije      | ID Intervencije                                                                                                              | imamo           |                                 | [ID_Prevoza]                    |
|                      |                                                                                                                              |                 | Doda se ID osnovne intervencije | [ID_Osnovnega_prevoza]          |
| ReaTime              | Čas srčnega zastoja                                                                                                          | nimamo          | vsebinski podatek               | [Opis_dogodka]/[Narocila_ekipe] |
| Time112              | Čas sprejema klica v dispečerski center/NMP (dvig telefona)                                                                  | Imamo           |                                 | [Dvig]                          |
| TeleCPR              | Ali je dispečer/NMP dal navodila po telefonu za oživljanje?                                                                  | imamo           |                                 | [Zacetek_TPO]                   |
| TimeTCPR             | Čas, ko je dispečer/NMP dal navodila po telefonu za oživljanje?                                                              | imamo           |                                 | [Zacetek_TPO]                   |
| ReaWitnes            | Ali se je srčni zastoj zgodil vpričo očividcev                                                                               | nimamo          | vsebinski podatek               | [Opis_dogodka]/[Narocila_ekipe] |
| CPRbystander3Time    | Čas, ko je pričel očividec z oživljanjem (TPO)                                                                               | nimamo          | vsebinski podatek               | [Opis_dogodka]/[Narocila_ekipe] |
| HelperCPR            | Ali je DCZ/NMP poslal osebo (ki bi lahko nudila pomoč/oživljanje) na kraj srčnega zastoja                                    | imamo           |                                 | [Aktivacija_PP]                 |
| HelperWho            | Katero osebo je DCZ/NMP poslal  (ki bi lahko nudila pomoč/oživljanje) na kraj srčnega zastoja                                | Pri nas vedno 3 |                                 |                                 |
| CPRhelper3Time       | Čas, ko je pričela oseba, ki jo je DCZ/NMP poslal na kraj zastoja (ki bi lahko nudila pomoč/oživljanje), z oživljanjem (TPO) | nimamo          | vsebinski podatek               | [Opis_dogodka]/[Narocila_ekipe] |
| TimeScene            | Čas prihoda NMP na kraj dogodka                                                                                              | imamo           |                                 | [Na_kraju_dogodka]              |
| AEDConn              | Uporaba AED s strani očividca - AED priključen pred prihodom NMP?                                                            | imamo           |                                 | [Na_kraju_AED]                  |
| AEDShock             | Ali je AED izvedel defibrilacijo pred prihodom NMP?                                                                          | Imamo           |                                 | [Zacetek_AED]                   |
| Def1Time             | Čas prve defibrilacije                                                                                                       | Imamo           |                                 | [Zacetek_AED]                   |
| LeftScene5Time       | Čas odhoda iz kraja dogodka/zastoja?                                                                                         | imamo           |                                 | [S_kraja_dogodka]               |
| HospitalArrival6Time | Čas prihoda v bolnišnico?                                                                                                    | imamo           |                                 | [Na_cilju]                      |

# Data quality
## Time stamps

Slovenian system does not sync clocks on the devices used to report time. This translates to calculated times error which causes inaccuracies, for example response times, time to first shock, etc.

This could be fixed in the future by using a purpose built time server or hardware to always tell the exact time.

# Lifepak15® data

EMS service of Maribor uses Lifepak15® to monitor patients. The data is stored in two ways, as a .png (for ECGs) and .pco (Physio case object file). The data transfer can be achieved with [DT Express](https://americanaed.com/wp-content/uploads/Accessing-Post-Event-Data.pdf) software, which transfers the files. 

Download center can be found [here](https://download.lifenetsystems.com/).

Good news is that the same files also come from other Physio Control products. It is probably possible to also extract data from the same brand AEDs.

Bad news is that license for reading the encrypted file is expensive, requires yearly subscription and quality check of the software using it by the developer.

Data is after download managed by [CODE-STAT®](https://www.strykeremergencycare.com/products/data-solutions/code-stat/) software
What can be machine-read is yet to be determined.

# Example data

At the beginning we worked with made up cases that were generated randomly with the file `examples.py` available [here](https://github.com/SterArcher/OHCA-registry-Slovenia/blob/api-dev/ohca/examples.py) which is based on the specifications in this [utstein.specs.json](https://github.com/SterArcher/OHCA-registry-Slovenia/blob/main/database/specs/utstein.values.en.json) file. The values for the example cases were chosen from the possible values uniformly at random with the help of phyton's random module. This of course does not represent the actual distibution of values and so these example cases can only be used to test the database and its functionality.

# List of EMS services in Slovenia

| **EMS team**                         | **Is part of SiOHCA registry** |
|--------------------------------------|:------------------------------:|
| OZG Gorenjske                        |                ❌               |
| RP UKCL                              |                ❌               |
| ZD Ajdovščina                        |                ❌               |
| ZD Bled                              |                ❌               |
| ZD Brežice                           |                ❌               |
| ZD Celje                             |                ❌               |
| ZD Cerknica                          |                ❌               |
| ZD Črnomelj                          |                ❌               |
| ZD Domžale                           |                ❌               |
| ZD Gornja Radgona                    |                ❌               |
| ZD Hrastnik                          |                ❌               |
| ZD Idrija                            |                ❌               |
| ZD Ilirska Bistrica                  |                ❌               |
| ZD Izola                             |                ❌               |
| ZD Jesenice                          |                ❌               |
| ZD Kamnik                            |                ❌               |
| ZD Kočevje                           |                ❌               |
| ZD Koper                             |                ❌               |
| ZD Kranj                             |                ❌               |
| ZD Krško                             |                ❌               |
| ZD Laško                             |                ❌               |
| ZD Lenart                            |                ❌               |
| ZD Lendava                           |                ❌               |
| ZD Litija                            |                ❌               |
| ZD Ljutomer                          |                ❌               |
| ZD Logatec                           |                ❌               |
| ZD Maribor                           |                ✅               |
| ZD Metlika                           |                ❌               |
| ZD Murska Sobota                     |                ❌               |
| ZD Nova Gorica                       |                ❌               |
| ZD Novo mesto                        |                ❌               |
| ZD Ormož                             |                ❌               |
| ZD Postojna                          |                ❌               |
| ZD Ptuj                              |                ❌               |
| ZD Radeče                            |                ❌               |
| ZD Ribnica                           |                ❌               |
| ZD Šentjur                           |                ❌               |
| ZD Sevnica                           |                ❌               |
| ZD Sežana                            |                ❌               |
| ZD Škofja Loka                       |                ❌               |
| ZD Slovenska Bistrica                |                ❌               |
| ZD Slovenske Konjice                 |                ❌               |
| ZD Šmarje pri Jelšah                 |                ❌               |
| ZD Tolmin                            |                ❌               |
| ZD Trbovlje                          |                ❌               |
| ZD Trebnje                           |                ❌               |
| ZD Velenje                           |                ❌               |
| ZD Zagorje                           |                ❌               |
| ZD Žalec                             |                ❌               |
| Zdravstveno reševalni center Koroške |                ❌               |
| ZSDZ NAZARJE                         |                ❌               |