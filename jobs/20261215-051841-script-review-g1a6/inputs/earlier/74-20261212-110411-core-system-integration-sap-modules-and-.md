# CSI and SAP Modules: POS, DPMS, IPVS, F&A, HRMS | हर acronym का काम

CSI के हर module और acronym को उसके काम से पहचानिए: counter, mail, accounts, HR, insurance, banking, codes, login और office IDs, और उनके traps।

## 1. आज का topic और पूरी तस्वीर

आज का topic है Core System Integration, यानी CSI, और उसके SAP modules।
CSI project, TCS ने 2013 में संभाला था।
इसने counter, mail, accounts और HR के काम को, एक जुड़ी हुई व्यवस्था में लाया।

पूरी तस्वीर इतनी है।
CSI में हर काम का अपना module था।
Counter के लिए एक, delivery के लिए एक, accounts के लिए एक, HR के लिए एक।
हर module का एक छोटा नाम है, यानी acronym।
Exam हर acronym का पूरा नाम पूछता है, और उसका काम भी।
साथ में कुछ codes और IDs हैं, जिनकी लंबाई और मतलब पूछे जाते हैं।

## 2. इस lecture के हिस्से

इस lecture के नौ हिस्से, screen पर हैं।
इन्हें चार groups में देखिए।
पहला group, नींव और counter: CSI, ERP और SAP; फिर POS और Back Office।
दूसरा group, mail और पैसा: DPMS, IPVS और mail के acronyms; फिर F&A।
तीसरा group, लोग और बाकी applications: HRMS, ESS और MSS; फिर CIS, CBS, ECMS, BI, HDMS और CRM।
चौथा group, codes, login और IDs: T-codes और GL codes; IAM, SSO और MAC binding; और Facility ID, profit centre और बाकी IDs।

## 3. Part 1 · CSI, ERP और SAP

पहले आज की व्यवस्था, छोटे में।
आज का platform है APT, यानी Advanced Postal Technology, IT 2.0 के तहत।
देशभर में ये 4 August 2025 से आया, 1.64 लाख से ज़्यादा post offices में।
Gujarat Circle में पहले: Phase 1 में 8 July 2025 से, और सभी post offices में 22 July 2025 से।

फिर भी CSI के module नाम और SAP codes, आज भी ज़रूरी हैं।
CSI का ढाँचा, और उस पर बने सवाल, इन्हीं से समझ आते हैं।

अब CSI का पूरा नाम।
CSI मतलब, Core System Integrator।
Integration मतलब, applications को ऐसे जोड़ना, कि जुड़ा हुआ काम और जानकारी एक से दूसरे तक जा सके।
एक उदाहरण लीजिए।
Counter पर एक transaction हुआ।
उसका एक पहलू service का है: customer को क्या सेवा मिली।
और दूसरा पहलू accounts का है: पैसा किस हिसाब में गया।
Integrated system, इन दोनों को अलग-अलग records नहीं मानता।
वो इन्हें आपस में जोड़ता है।

CSI project, Tata Consultancy Services, यानी TCS, ने 2013 में संभाला।
इसका दायरा, सात कामों का; list screen पर।
मोटे तौर पर दो groups: counter, mail और retail के काम; और finance, accounts और HR।
साथ में, बाकी system integrators के साथ integration भी।
CSI ने इन सब कामों को, एक central server वाली व्यवस्था की ओर बढ़ाया।

अब तीन शब्द, जो साथ आते हैं।
CSI, यानी Core System Integrator।
ये वो project segment है, जो डाक के बड़े applications और कामों को जोड़ता है।
ERP, यानी Enterprise Resource Planning।
ये organisation के resources और कामों को, एक जुड़े तरीके से संभालने की व्यवस्था है।
SAP, यानी Systems, Applications and Products in Data Processing।
ये वो software platform है, जिस पर CSI के बड़े काम चले।
जैसे finance, accounting और human resources।
SAP का छोटा पूरा नाम भी चलता है: Systems, Applications and Products।

फ़र्क एक line में।
ERP, एक तरीका है, और उसका software solution।
SAP, वो platform है जिस पर ये solution बना।
और CSI, डाक का integration project है।
तीनों जुड़े हैं, पर तीनों का मतलब एक नहीं।

Exam में SAP के पूरे नाम पर, दो शब्दों का trap आता है।
सही शब्द है Applications, Applicable नहीं।
और Products, Production नहीं।

और सबसे बड़ा trap, अक्षरों का क्रम।
CSI मतलब Core System Integrator।
CIS मतलब Core Insurance Solution, जो insurance का system है।
CSI और CIS, दो अलग चीज़ें हैं।

## 4. Part 2 · POS और Back Office

अब counter।
POS मतलब, Point of Sale।
ये वो application है, जिससे counter operator बिक्री करता है।
और counter के बाकी transactions भी, जो इसमें उपलब्ध हैं।
CSI व्यवस्था में, POS से accountable articles और money orders की booking होती थी।
e-payment services से payment ली जाती थी।
और postal सामान बेचा जाता था।

Counter का Postal Assistant, customer से सीधे बात करता है।
Application में transaction दर्ज होता है, और मिली या दी गई रकम भी।
एक बात ध्यान रखिए।
Banking और insurance की services, अपने-अपने applications से जुड़ी हैं।
Counter पर banking का option दिख जाए, तो POS, core banking system नहीं बन जाता।
Insurance के option से, core insurance system भी नहीं।

POS व्यवस्था के तीन हिस्से थे।
पहला, POS Counter।
इसे counter operator चलाता है; रोज़ की बिक्री और customer के transactions के लिए।
दूसरा, POS Back Office।
ये supervisor या Postmaster के हाथ में है।
Counter की setting, काम का बँटवारा, सामान और cash पर control, reports, और office का control।
तीसरा, POS Central Data Centre।
ये central CSI administration के पास है।
Central setting, master data, और system में post office का setup।
और SAP और post offices के साथ, data का लेन-देन।

अब Back Office को ठीक से समझिए।
Back Office, POS का supervisory हिस्सा है।
ये F&A, यानी Finance and Accounts module, को counter application से जोड़ता है।

Stamps, Indian Postal Orders और stationery का main stock, F&A के ज़रिए रखा जाता है।
CSI की भाषा में, इन चीज़ों को materials कहते हैं।
Back Office, counter के काम के लिए ज़रूरी cash और materials लेता है।
फिर उन्हें allot किए गए counters को देता है।
Counter operator, transactions शुरू करने से पहले, ये allocation accept करता है।

तो क्रम याद रखिए।
F&A से Back Office, और Back Office से POS Counter।
Counter का cash और materials, वापसी में भी Back Office से ही जाते हैं।
इस व्यवस्था में, F&A सीधे counter को सामान नहीं देता।
यानी बीच में हमेशा Back Office है।

Back Office के बाकी छह काम, screen पर।
ये counters, office data, reports, और cash और accounts की जाँच से जुड़े हैं।
IPVS के ज़रिए despatch के काम पर control भी, इन्हीं में है।
PO Begin और PO End भी, office स्तर के काम हैं।
ये दोनों, POS Back Office में होते हैं।

अब online और offline।
CSI वाला POS, online और offline, दोनों mode में चल सकता था।
POS और POS Back Office, Java applications थे।
इनमें local स्तर पर काम करने की क्षमता थी।
पर SAP के applications को online connection चाहिए था।
जैसे F&A और DPMS।
तो offline चलना, उस खास application और काम की बात है।
इसका मतलब ये नहीं, कि उससे जुड़ी हर banking, insurance या central service, network के बिना पूरी हो जाए।

Exam में यहीं confusion होता है।
Counter का काम, और Back Office का supervisory काम, दो अलग काम हैं।

## 5. Recap · Part 1 और 2

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
APT, IT 2.0 का platform है; CSI project TCS का था।
CSI, Core System Integrator; ERP, Enterprise Resource Planning; SAP, Systems, Applications and Products in Data Processing।
POS, Point of Sale: counter की बिक्री और transactions।
POS के तीन हिस्से: Counter, Back Office और Central Data Centre।
F&A से Back Office, Back Office से counter; POS offline चल सकता था, SAP को online चाहिए।

## 6. Part 3 · DPMS, IPVS और mail के acronyms

Mail operations मतलब, article लेने से लेकर delivery तक का पूरा काम।
Article स्वीकार करना, उसे तैयार करके network में आगे भेजना।
उसकी progress दिखाना, और delivery पूरी करना।
इस काम के अलग हिस्सों के लिए, अलग applications हैं।

पहला, DPMS।
DPMS मतलब, Delivery and Postman Management System।
Exam के सवालों में छोटा रूप भी आता है: Delivery Postman Management System।
इसका काम है, delivery office का काम संभालना।
Postmen को articles देना, और फिर उनकी delivery के नतीजे और हिसाब दर्ज करना।

CSI व्यवस्था में DPMS के सात काम थे; list screen पर।
इन्हें तीन groups में देखिए: articles, electronic money orders, और हिसाब और BO।
इनमें सबसे ज़रूरी दो काम।
Registered letters, Speed Post articles और parcels, Postmen को देना, और उनकी वापसी लेना।
और window delivery।

DPMS में supervisor का control भी है।
Insured articles की receipt पर, supervisor verification करता है।
eMO, Postman को देने से पहले, supervisor की approval।
और redirect या वापस आए eMO पर भी।
ये सब, DPMS के अंदर delivery के controls हैं।

एक और नाम, PMA।
PMA मतलब, Postman Mobile Application।
ये mobile device से delivery के काम में मदद करता है।
DPMS, delivery management system है।
PMA, पहले की व्यवस्था में delivery से जुड़ा mobile application है।

अब IPVS।
IPVS मतलब, India Post Visibility System।
Visibility मतलब, article के सफ़र का हर दर्ज stage देख पाना।
IPVS, mail tracking, bag closing और despatch से जुड़ा है।

Post office की despatch में, ये ऐसे चलता था।
Booked articles, और आगे भेजे जाने वाले articles, IPVS के ज़रिए despatch में आते थे।
IPVS में articles, bags में invoice होते थे।
फिर bag close होता था, और despatch।
Insured bag बंद करते समय, IPVS में supervisor verification होता था।

IPVS, पूरे mail network में चलता है।
Post office की despatch में भी, और Railway Mail Service के काम में भी।
ये किसी एक तरह के office तक सीमित नहीं।
कुछ papers में IPVS को, सिर्फ RMS का बताया जाता है।
पर याद रखिए, post office की despatch भी IPVS से ही होती है।

DPMS और IPVS का फ़र्क, एक line में।
DPMS, delivery और Postman का काम।
IPVS, visibility, bagging और despatch।

अब mail के सात और acronyms, table में screen पर।
इन्हें काम से पहचानिए: booking, scheduling, sorting और transport।
Booking के लिए MBE, यानी Mail Booking Engine।
Sorting के लिए SPS, यानी Sort Program System; ये mail processing के sort programmes संभालता है।
Scheduling के तीन नाम हैं: MLASS, LSS और SSS।
और transport के लिए TMS।
TMS का पूरा नाम, Transport Management System।
Transportation Management System भी लिखा जाता है।

सबसे बड़ा trap, LSM और LSS।
LSM मतलब, Letter Sorting Machine।
ये एक machine है, कोई software module नहीं।
LSS मतलब, Labour Scheduling System।
ये operational काम के लिए labour की scheduling है।

Mail operations में, philately, franking, Logistics Post, reports और tracking भी आते हैं।
तो हर acronym के साथ, दो चीज़ें याद रखिए।
उसका पूरा नाम, और उसका काम।

## 7. Part 4 · F&A: finance और accounts

F&A मतलब, Finance and Accounts।
Module के नाम में, Finance and Accounting भी लिखा जाता है।
CSI व्यवस्था में, F&A, SAP पर चलता है।

Service का transaction, और उसकी accounts की entry, जुड़ी हैं; पर एक नहीं।
POS, counter का transaction दर्ज करता है।
F&A, उसका हिसाब, treasury और financial reports संभालता है।

SAP का accounting, double-entry system पर चलता है।
मतलब हर accounting transaction का, एक debit असर होता है, और उसके बराबर एक credit असर।
इससे financial transactions का हिसाब, व्यवस्थित तरीके से दर्ज होता है, और जाँचा जा सकता है।

F&A के छह बड़े काम, screen पर।
पहला, treasury: office का cash, और उससे जुड़े transactions।
दूसरा, cash remittances: HO और SO के बीच, और SO और BO के बीच भेजे गए cash का हिसाब।
तीसरा, materials: stamps, IPOs और stationery का main stock, और नीचे के offices को उनकी supply।
बाकी तीन: office accounts, cash books और reports, और accounts branch का काम।
उनकी details screen पर; accounts branch के काम में reconciliation भी आता है।

Reconciliation मतलब, जुड़े हुए records का मिलान।
जहाँ फ़र्क दिखे, उसकी वजह बतानी है या उसे ठीक करना है।
ये accounts का control है।
Mail booking या delivery का काम नहीं।

अब पाँच काम, और हर काम का application।
Counter का transaction, POS में।
Counter का allocation, और counter के cash और materials की निगरानी, Back Office में।
Financial accounts और treasury records, SAP वाले F&A में।
Delivery और Postman की वापसी, DPMS में।
और mail bags बंद करके despatch करना, IPVS में।

एक बारीक सवाल।
HO से SO को, IPO का stock भेजा गया।
ये accounts की supply है, तो F&A।
पर office के supervisory stock से, उसके allot किए counter को stock दिया गया।
ये Back Office का काम है।
सवाल में देखिए, supply कहाँ जा रही है।
वही बताता है कि काम किसका है।

Exam में trap: Back Office, counter को F&A से जोड़ता है।
पर Back Office, accounts module का दूसरा नाम नहीं है।

## 8. Recap · Part 3 और 4

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
DPMS, Delivery and Postman Management System: delivery, Postman को issue और वापसी, window delivery।
IPVS, India Post Visibility System: visibility, bag closing और despatch।
MBE, Mail Booking Engine; SPS, Sort Program System; LSM machine है, LSS labour scheduling।
F&A, Finance and Accounts, SAP पर: treasury, cash remittances, materials और reports।
HO से SO की stock supply, F&A का काम।

## 9. Part 5 · HRMS, ESS और MSS

अब लोग।
HR मतलब, Human Resources।
HRMS मतलब, Human Resource Management System।
इसका काम, कर्मचारी की जानकारी और उसकी service से जुड़े काम संभालना।
भर्ती से लेकर retirement तक।

CSI व्यवस्था में, HR और HRMS, CSI का हिस्सा हैं।
इनके बड़े काम, SAP पर चलते हैं।
ये customer की banking से अलग हैं, जो Finacle में होती है।
और insurance processing से भी, जो McCamish में होती है।

HR के आठ काम, screen पर।
इन्हें तीन groups में देखिए: records और पैसा; career और staff; training और requests।
दो काम ख़ास याद रखिए।
हर कर्मचारी की unique पहचान और records।
और कर्मचारी की अपनी requests, जैसे leave, loan या advance की application।

अब दो portals, जो exam में साथ आते हैं।
ESS मतलब, Employee Self Service।
इसमें कर्मचारी अपनी permitted जानकारी देखता है, और अपनी requests भेजता है।
MSS मतलब, Manager Self Service।
इसमें authorised manager या controlling authority, requests देखते हैं।
और अपने managerial काम करते हैं।

एक उदाहरण।
एक कर्मचारी ने leave की request भेजी, ESS से।
Leave sanction करने वाली competent authority, request देखती है।
और अपना फैसला, MSS से दर्ज करती है।
पर MSS का access, officer को उसकी powers से ज़्यादा leave देने का हक़ नहीं देता।
तो याद रखिए: ESS में कर्मचारी की request; MSS में authorised manager का फैसला।

कर्मचारी से जुड़े कुछ और नाम।
PIS के दो पूरे नाम मिलते हैं।
CSI में, Personal Information System।
APT की role list में, Personnel Information System।
दोनों, कर्मचारी की जानकारी से जुड़े हैं।

SSS मतलब, Staff Scheduling System; staff के schedules।
इसे mail वाले LSS से अलग रखिए।
LSS, Labour Scheduling System है।

अब एक trap, LMS का।
Training में, LMS मतलब Learning Management System।
APT के leave management में, LMS मतलब Leave Management System।
और LMS का मतलब, Lead Management System भी हो सकता है।
तो जिस acronym के एक से ज़्यादा पूरे नाम हों, वहाँ सवाल का context पढ़िए।

## 10. Part 6 · CIS, CBS, ECMS, BI, HDMS और CRM

अब वो applications, जो CSI से अलग काम करते हैं।
पहले FSI का पूरा नाम।
FSI मतलब, Financial System Integrator।
कुछ papers में Financial Services Integrator लिखा जाता है।

CIS मतलब, Core Insurance Solution।
ये Postal Life Insurance और Rural Postal Life Insurance का काम संभालता है।
यानी PLI और RPLI।
Technology वाला ये core insurance solution, 2014 में आया।
CIS का application है McCamish।
ये Infosys से जुड़ा है।
McCamish एक product का नाम है, acronym नहीं।
इसलिए इसका कोई पूरा नाम मत गढ़िए।

CBS मतलब, Core Banking Solution।
इसका application है Finacle; ये भी Infosys से जुड़ा है।
CBS और CIS, दोनों FSI में आते हैं।

तीन नाम, एक line में।
CSI, डाक और administration के बड़े कामों को जोड़ता है।
CIS, insurance।
CBS, banking।

अब ECMS।
ECMS मतलब, Enterprise Content Management System।
इसका काम है, electronic documents और content को capture करना, रखना, व्यवस्थित करना, और ज़रूरत पर निकालना।
Financial services में, ये Finacle और McCamish के documents संभालता है।
सबसे ज़्यादा पूछा जाने वाला उपयोग: McCamish के insurance काम के लिए documents upload करना।
ECMS का solution था, IBM FileNet।

तीन तरह की scanning, अलग रखिए।
Document को ECMS में scan या upload करना, document management है।
POS में article book करना, booking है।
और network में article की आवाजाही दर्ज करने के लिए scan करना, mail का काम है।

अब BI।
BI मतलब, Business Intelligence।
CSI व्यवस्था में, BI, CSI से जुड़ा है।
ये दर्ज जानकारी का analysis करके reports देता है।
ताकि management, काम का प्रदर्शन समझे और फैसले ले सके।
Drill-down report मतलब, summary से शुरू करके, उसकी detail तक जाना।
CSI के employee portal पर, MIS reports मिलती हैं।
ये reporting access का उदाहरण है।
Report portal से खुले, तब भी उसका काम management information ही रहता है।

अब HDMS और CRM।
HDMS मतलब, Help Desk Management System।
ये technical problems दर्ज करने और उनका follow-up करने के लिए है।
Help desk का ticket, problem को पहचानता है।
और बताता है कि उस पर काम कहाँ तक पहुँचा।
CRM मतलब, Customer Relationship Management।
ये customer से संपर्क और customer service का काम है, complaints समेत।
तो HDMS, technical support; CRM, customer के साथ रिश्ता और सेवा।

ये छहों, एक table में screen पर।
CIS और McCamish insurance; CBS और Finacle banking।
ECMS documents; BI analysis; HDMS technical support; CRM customer service।

अब एक नया शब्द, API।
API मतलब, Application Programming Interface।
इससे applications आपस में data का लेन-देन करते हैं।
SB Order 09/2026, 24 July 2026 का है।
उसके साथ की SOP, APT में accounting के लिए API integration बताती है।
CBS के उन transactions के लिए, जो Finacle और DREAM App में होते हैं।
यही integration का मतलब है।
Banking का transaction एक application में, और उसका accounting data दूसरे में; दोनों जुड़े हुए।

Exam में trap: ERP, CRM और IPVS, CSI से जुड़े हैं।
और RH मतलब Rural Hardware, जो एक अलग project stream है।

## 11. Recap · Part 5 और 6

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
HRMS, Human Resource Management System: भर्ती से retirement तक।
ESS, Employee Self Service, कर्मचारी की request; MSS, Manager Self Service, authorised manager का फैसला।
SSS, Staff Scheduling System; LMS का मतलब context से।
CIS, Core Insurance Solution, McCamish; CBS, Core Banking Solution, Finacle।
ECMS, Enterprise Content Management System; BI, Business Intelligence; HDMS, Help Desk Management System।

## 12. Part 7 · T-codes और GL codes

अब codes।
T-code मतलब, Transaction Code।
T का मतलब है, Transaction।
T-code एक छोटा code है, जिससे SAP का कोई transaction, report या function खुलता है।
ये बताता है, कौन सा काम करना है।
ये office, कर्मचारी, या ledger account नहीं बताता।

CSI वाले SAP के सात ज़रूरी T-codes, table में screen पर।
पहले तीन जो सबसे ज़्यादा पूछे जाते हैं।
ZFR DAY NEW, Daily Account के लिए, यानी DTR।
DTR मतलब, Daily Transaction Report।
MIGO, goods या materials की आवाजाही के लिए।
जैसे BOs को stamps की supply।
MB51, material documents की report; materials की receipt या issue की entries जाँचने के लिए।
बाकी चार codes, cash-book report, voucher posting, cash remittance और cheque remittance के हैं।
उन्हें screen पर देख लीजिए।

Daily Account वाले code की spelling ध्यान से।
ZFR, फिर DAY, फिर NEW।
DAY और NEW की जगह बदल दें, तो वो दूसरा code बन जाता है।

दो और abbreviations।
TCB मतलब, Treasurer's Cash Book।
इसकी display को, treasurer cash balance report भी कहते हैं।
तो TCB, treasury के cash की reporting है, DTR नहीं।
ECP, SAP system का एक option है।
DPMS का Set Open करने के लिए, ECP चुना जाता है।
ये एक system label है।
इसे Daily Account बनाने वाले T-code से मत मिलाइए।

अब GL code।
GL मतलब, General Ledger।
GL code बताता है, कोई financial entry किस account में दर्ज होगी।
CSI वाले SAP में, GL code 10 digits का होता है।

फ़र्क, दो सवालों में।
T-code बताता है: कौन सा काम खोलना है?
GL code बताता है: रकम किस ledger account में दर्ज होगी?

अब cash के दो accounts, और उनके GL codes, screen पर।
DOP Cash, office का main cash account।
POS Cash, counter के transactions वाला cash।
दोनों codes, 48671000 से शुरू होते हैं।
DOP Cash के आख़िर में 10, और POS Cash के आख़िर में 11।

Counter का cash, दिन के अंत में मिलाया जाता है।
फिर Back Office से होकर, F&A में जाता है।
वहाँ वो DOP Cash का हिस्सा बन जाता है।
इसलिए दिन के अंत में, POS Cash, 0 होना चाहिए।
और DOP Cash का balance, office में रखे असली cash से मिलना चाहिए।

एक और लंबाई का trap।
CSI में, 15 digits वाले सरकारी Head of Account की जगह, 10 digits का GL code आया।
दोनों accounts की जानकारी देते हैं, पर दोनों अलग code systems हैं।
तो 15 digits, Head of Account की लंबाई है; और 10 digits, GL code की।

और आख़िर में एक बात।
ये सब CSI वाले SAP के codes के उदाहरण हैं।
इनसे पहले के functions पहचाने जाते हैं।
इसका मतलब ये नहीं, कि APT में भी यही commands, या यही accounts की setting है।

Exam में trap: GL code, account की पहचान है; ये transaction चलाने का command नहीं।

## 13. Part 8 · IAM, SSO और MAC binding

अब login और access।
IAM मतलब, Identity and Access Management।
ये user की पहचान, और उसे मिली permissions से जुड़ा है।
कर्मचारी की पहचान सही हो, तो भी उसे हर transaction की permission अपने-आप नहीं मिलती।

दो शब्द अलग रखिए।
Authentication, जाँचता है कि user कौन है।
Authorisation, तय करता है कि user कौन से काम कर सकता है।
जैसे counter operator और supervisor, दोनों सही कर्मचारी हैं।
पर दोनों के permitted काम अलग हैं।

Roles, authorised controlling या role-management authority देती है।
CSI की भाषा में, हर कर्मचारी का employee ID, 8 digits का होता है।
ID बताता है कि कर्मचारी कौन है।
और उसके roles बताते हैं, कि वो application में क्या कर सकता है।

IM मतलब, Identity Management।
CSI में, IM portal से CSI IDs संभाली जाती थीं।
Password set या reset करना, roles देना, और user accounts चालू या बंद करना।
IAM, पहचान और permissions का पूरा control है।
IM, वो portal है, जहाँ account management का काम होता है।

अब SSO।
SSO मतलब, Single Sign On।
User एक common sign-on से login करता है।
और उन जुड़े हुए applications तक पहुँचता है, जिनकी उसे permission है।
Single Sign On का मतलब, हर जगह access नहीं।
सही roles फिर भी चाहिए।
और SSO का पूरा नाम Single Sign Off नहीं; option में ये लिखा हो, तो गलत।

अब MAC।
MAC मतलब, Media Access Control।
MAC address, किसी network interface की पहचान है।
MAC binding मतलब, access या counter की setting को, एक पहचाने हुए device से बाँध देना।
Counter पर इसका फ़ायदा: counter की वही setting, किसी और system पर मनमर्ज़ी से नहीं चलाई जा सकती।
तो दो अलग सवाल हैं।
Employee ID बताता है, system कौन चला रहा है।
MAC binding बताता है, कौन सा device इस्तेमाल हो रहा है।

MAC binding, network access control का concept है।
Project segments के सवाल में, ये NI से जुड़ता है, यानी Network Integrator।
POS counter पर इस्तेमाल होने से, MAC का पूरा नाम नहीं बदलता।

अब login और account lock।
बार-बार गलत login करने से, account lock हो सकता है।
Locked user को, authorised Role Management के functions संभालते हैं।
Account lock और password reset, user account management के काम हैं।
IT 2.0 में, locked user का काम, Divisional Head के पास है।
उनके Role Management, User Account Management और Manage User functions में।

और password।
अपना password गुप्त रखना, हर कर्मचारी की अपनी ज़िम्मेदारी है।
Office एक हो, तो भी password सबका साझा नहीं होता।

Exam में trap: सही पहचान, सही role, और पहचाना हुआ device, तीनों अलग शर्तें हैं।

## 14. Recap · Part 7 और 8

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
T-code, Transaction Code; ZFR DAY NEW से Daily Account, यानी DTR।
MIGO, materials की आवाजाही; MB51, material documents की report।
GL, General Ledger, 10 digits; DOP Cash का code 10 पर, POS Cash का 11 पर खत्म।
IAM, Identity and Access Management; SSO, Single Sign On।
MAC, Media Access Control; employee ID, 8 digits।

## 15. Part 9 · Facility ID, profit centre और बाकी IDs

आख़िरी हिस्सा, office की पहचान।
Facility ID, CSI में हर office को दी गई unique पहचान है।
ये बताता है, operational काम में कौन सा office है।

Facility ID में 13 characters होते हैं।
पहले 2 letters, फिर 11 digits।
कुछ सवाल इसे ढीले तरीके से, 13 digits का ID कह देते हैं।
सही बात है: 13 characters का alphanumeric ID।
क्योंकि पहले दो characters, letters हैं।

ये पहले दो letters, office का type बताते हैं।
सात prefixes, table में screen पर।
तीन administrative offices के: Circle, Region और Division।
तीन post offices के: Head, Sub और Branch।
और एक, Mail Office का।
Exam में trap: PO का मतलब Sub Post Office है।
HO, Head Post Office; और BO, Branch Post Office।

बाकी positions का क्रम भी, table में screen पर।
ऊपर से नीचे चलता है।
पहले office type, फिर Circle, Region, Division।
फिर Head Office, Sub Office, और Branch Office का हिस्सा।
Region, यहाँ position 5 पर है।

अब profit centre।
Profit centre, accounts की पहचान है।
इससे किसी unit की financial activity दर्ज होती है, और उसकी report बनती है।
CSI में profit centre ID, 10 digits का होता है।
इसमें letters नहीं, सिर्फ numbers।

इसकी positions, Facility ID से अलग हैं; table screen पर।
क्रम वही है: Circle, Region, Division, Head Office, Sub Office, Branch Office।
पर यहाँ office type का हिस्सा नहीं।
इसलिए, profit centre का तीसरा digit, Region बताता है।
Facility ID में Region, position 5 पर है।
Profit centre में, तीसरे digit पर।

Profit centre का ज़रूरी fact, एक बार फिर।
10 digits, और Region तीसरे digit पर।

दो और accounts के शब्द।
Cost centre, खर्च की ज़िम्मेदारी बताता है।
Fund centre, budget या fund की ज़िम्मेदारी।
ये centre codes भी, 10 digits के हैं।
Profit centre, cost centre और fund centre, office की accounts setting में जुड़े हो सकते हैं।
पर बराबर लंबाई से, इनका काम एक नहीं हो जाता।
और इनमें से कोई भी, Facility ID नहीं है।
डाक की व्यवस्था में, किसी office का cost centre, उसके Head Post Office का profit centre होता है।

अब पाँच पहचानें, साथ में।
Employee ID, व्यक्ति की पहचान।
Facility ID, operational office की।
Profit centre, accounts की unit की।
GL code, ledger account की।
और T-code, SAP का वो काम, जिसे खोलना है।

एक और ID, banking की।
SOL मतलब, Service Outlet; ये Finacle में आता है।
डाक का SOL ID, 8 digits का होता है।
पहले 6 digits, उस जगह का PIN code।
और आख़िरी 2, office की पहचान।
SOL ID, banking application की चीज़ है।
Facility ID और profit centre, CSI की।

एक सावधानी।
किसी सवाल में Facility ID की लंबाई 10 वाला option दिखे, तो उससे ये मत मान लीजिए, कि Facility ID कभी 10 digits का बना।
सही बात यही है।
Facility ID, 13 characters; profit centre, 10 digits।

और आख़िरी trap।
GL code भी 10 digits, profit centre भी 10 digits।
पर GL code, account बताता है।
Profit centre, accounts की unit बताता है।

## 16. याद रखने वाली बातें

अब पूरे topic को छोटे में, एक बार फिर देख लेते हैं।
पहली बात, नींव।
CSI मतलब Core System Integrator, TCS का project।
ERP, Enterprise Resource Planning; SAP, Systems, Applications and Products in Data Processing।
CIS, Core Insurance Solution, अलग चीज़ है।
आज का platform APT है, IT 2.0 के तहत।

दूसरी बात, counter और पैसा।
POS, Point of Sale, counter की बिक्री।
F&A, Finance and Accounts, SAP पर चलता है।
Stock का क्रम: F&A से Back Office, और Back Office से POS Counter।

तीसरी बात, mail।
DPMS, Delivery and Postman Management System, delivery और Postman का काम।
IPVS, India Post Visibility System, visibility, bag closing और despatch।
LSM, Letter Sorting Machine है; LSS, Labour Scheduling System।

चौथी बात, लोग।
HRMS, Human Resource Management System।
ESS में कर्मचारी की request, MSS में authorised manager का फैसला।
LMS का पूरा नाम, context से पढ़िए।

पाँचवीं बात, codes और IDs की लंबाई।
GL code 10 digits, profit centre 10 digits, और उसका तीसरा digit Region।
Facility ID 13 characters: 2 letters और 11 digits; PO मतलब Sub Post Office।
Employee ID 8 digits, और SOL ID भी 8 digits।
ZFR DAY NEW, Daily Account के लिए।

और आख़िरी बात, नाम को काम से जोड़िए।
पहले काम पहचानिए, फिर उसका application।
Counter की बिक्री, POS।
Counter की निगरानी, Back Office।
Mail की visibility और despatch, IPVS।
Delivery और Postman, DPMS।
Accounts, F&A।
कर्मचारी का काम, HRMS, ESS या MSS।
Banking, Finacle; insurance, McCamish; documents, ECMS।
Management का analysis, BI; और technical support, HDMS।

## 17. Close

हर acronym के पीछे, counter पर बैठा कोई साथी है, जिसका काम वो आसान करता है।
काम पहचानिए, नाम खुद याद रह जाएगा।
