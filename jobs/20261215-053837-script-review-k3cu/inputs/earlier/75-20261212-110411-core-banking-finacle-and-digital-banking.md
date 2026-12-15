# Core Banking (Finacle) and Digital Banking Terms | Finacle के commands और शब्द

Finacle और उसके आस-पास की digital banking, एक-एक शब्द से: हर ID, command, channel और हिसाब का नियम क्या करता है, कौन करता है, और कौन-से numbers याद रखने हैं।

## 1. आज का topic और पूरी तस्वीर

आज का topic है Core Banking Solution, उसका application Finacle, और digital banking के शब्द।
CBS मतलब Core Banking Solution।
ये banking offices को, एक common system से जोड़ता है।
POSB का सारा banking काम, Finacle नाम के application में होता है।

पूरी तस्वीर एक साथ।
Finacle में हर office, हर customer और हर खाते की अपनी पहचान है।
हर काम का अपना command है।
और हर लेनदेन का हिसाब, एक तय जगह पर जाता है।
इसके चारों तरफ़ digital channels हैं: ATM, NEFT, internet banking, IPPB और Aadhaar e-KYC।

इस lecture के 18 हिस्से screen पर हैं, पाँच groups में।
पहला group, Finacle खुद: पहचान के records, commands, और दिन का समापन।
दूसरा, पैसा निकालने और भेजने के channels: ATM, NEFT और RTGS।
तीसरा, customer की online सेवाएँ: internet banking, cheque book, और IPPB।
चौथा, Aadhaar e-KYC, counter पर और BO में।
और पाँचवाँ, office का हिसाब: accounting, मिलान, ब्याज का सुधार, और शिकायत के numbers।

## 2. Part 1 · CBS, Finacle और पहचान के records

CBS की वजह से, customer किसी दूसरे CBS office में भी allowed banking सेवा ले सकता है।
खाते और सेवा के नियमों के साथ।
ऐसे eligible लेनदेन के लिए, खाता transfer करवाने की ज़रूरत नहीं।

Finacle, POSB के काम का banking application है।
इसे Infosys Technologies ने बनाया, और Department of Posts के लिए customise किया।
खाता खोलना, जमा और निकासी दर्ज करना, ledger रखना, और banking reports बनाना।
ये सब Finacle के काम हैं।

Finacle, IT Modernisation Project की FSI stream से आया।
FSI मतलब Financial System Integrator।
कुछ papers इसे Financial Services Integrator लिखते हैं; बात वही है।
CAG की report भी, FSI के रूप में Infosys का नाम देती है।
FSI में दो solutions थे, core banking और core insurance।
साथ में delivery channels भी: ATM, Internet और Mobile Banking, IVR और SMS।

Exam में यहीं confusion होता है।
Finacle, banking के लिए है।
McCamish, PLI और RPLI insurance के लिए।
और CSI platform पर, finance, accounts और HR का काम SAP में होता है।

अब पहचान के छह शब्द, screen की table में।
इन्हें तीन सवालों से याद रखिए: कौन-सा office, कौन-सा customer, और कौन-सा खाता।
SOL मतलब Service Outlet, यानी CBS वाला post office।
SOL ID, Finacle में उस office की पहचान है।
CIF मतलब Customer Information File, यानी customer की जानकारी का record।
CIF ID, customer को पहचानती है, किसी एक खाते को नहीं।
Account number, एक खास SB, RD या दूसरे scheme खाते को पहचानता है।
और Teller Cash ID, counter operator के cash account की पहचान है।

अब अंकों की गिनती।
SOL ID, 8 अंकों की।
SB account number, 12 अंकों का।
Teller Cash ID भी 12 अंकों की।
इसमें पहले 8 अंक SOL ID के, फिर 4 अंकों का एक number।
RD और PPF के loan account number, 13 अंकों के होते हैं।
Main account number के आख़िर में, एक 1 जोड़कर।

एक customer के कई scheme खाते, एक ही CIF से जुड़ सकते हैं।
हर खाते के लिए नया CIF बनाने से, duplicate customer records बनते हैं।
Mobile number और CIF भी, दो अलग पहचान हैं।
एक mobile number, ज़्यादा से ज़्यादा 5 CIFs से जुड़ सकता है।

अब दो मिलते-जुलते शब्द।
Account SOL मतलब, वो office जहाँ खाता है।
Transaction SOL मतलब, वो office जहाँ लेनदेन हुआ।
ये दोनों अलग हो सकते हैं।
जैसे खाता Chennai GPO में है, और counter पर जमा New Delhi GPO में हुई।
तो Account SOL है Chennai GPO, और Transaction SOL है New Delhi GPO।
Option कहे कि दोनों हमेशा एक ही office होते हैं, तो गलत।

अब staff की तरफ़।
Staff की User ID, system चलाने वाले कर्मचारी को पहचानती है।
इसे customer की CIF ID, account number या office की SOL ID से मत मिलाइए।
Password गुप्त रखना, कर्मचारी की अपनी ज़िम्मेदारी है।

आम Maker–Checker व्यवस्था में, एक authorised user काम दर्ज करता है।
दूसरा authorised user, उसे verify करता है।
कुछ Aadhaar वाले काम, अपने-आप post और verify हो जाते हैं।
पर तय जाँच, documents की जाँच और supervision की ज़िम्मेदारी, फिर भी रहती है।

और आज की व्यवस्था।
IT 2.0 के तहत, Advanced Postal Technology यानी APT का देशभर rollout, 4 August 2025 को शुरू हुआ।
Gujarat Circle में ये पहले आया; उसकी दो तारीखें screen पर।
POSB, banking के लिए Finacle ही चलाता है, और उसका accounting data APT में जुड़ता है।
तो APT आने से, Finacle या POSB खाते ख़त्म नहीं हुए।

## 3. Part 2 · Finacle के commands

Finacle command, या menu code, application के एक काम को पहचानता है।
हर command का काम याद कीजिए।
और पाँच तरह के काम अलग रखिए: opening, modification, verification, enquiry और closure।
Command पता होने से, कर्मचारी को वो काम करने का अधिकार नहीं मिल जाता।

पहले customer के CIF वाले पाँच commands, screen की table में।
CCRC से CIF बनता है, शुरुआती काम के साथ।
CMRC से CIF की जानकारी बदली या verify होती है, नए CIF का verification भी।
HCCA से CIFs merge होते हैं।
HCRV, Customer 360-degree view देता है।
और CCIFINQ से, mobile या Aadhaar की जानकारी से CIF की enquiry।

इनमें दो पर सवाल बनते हैं: HCCA मतलब CIF merger, और HCRV मतलब 360-degree view।
360-degree view, customer से जुड़ी सारी जानकारी एक जगह दिखाता है।
CIF merger, customer के records का काम है।
ये customer का कोई एक खाता बंद करने से अलग है।

अब SB और RD के दस commands, screen पर, दो groups में।
दोनों में पाँच-पाँच काम: खोलना, opening verify करना, बदलाव, पैसे का लेनदेन, और closure।
दो सबसे ज़रूरी: SB खोलना CASBAO से, और RD खोलना CRDOAAC से।

अब TD, MIS, certificates और SCSS के दस commands, screen की table में।
CMISAOP से TD, MIS, NSC या KVP खाते खुलते हैं।
इनका closure HCAACTD से होता है।
SCSS के closure में भी, यही command चलता है।
SCSS खोलने, verify करने और बदलाव के, अपने तीन commands हैं।

1 July 2016 से पहले जारी NSC और KVP certificate records के, अलग commands हैं।
CSCACM से उनमें बदलाव, और CSCCAAC से उनका closure या closure का verification।
ये तारीख, पुराने certificate records को, बाद की account और passbook व्यवस्था से अलग करती है।
Scheme का नाम एक हो, तब भी पुराने certificate का command, नए खाते पर नहीं चलता।

अब PPF और आम commands, ग्यारह, screen पर।
PPF खोलने, verify करने, जमा और निकासी के commands, table में हैं।
और CINTC से, interest certificate बनता है।

चार commands, जानकारी दिखाते या छापते हैं, पर हर एक का काम अलग है।
HACLI, account ledger की enquiry है।
HFINRPT, Finacle reports बनाता है।
HPR, बनी हुई reports दिखाता या छापता है।
और HPBP, customer की passbook छापता है।
तो report बनाना HFINRPT से, और बनी report लेना HPR से।

अब e-KYC के लिए जोड़े या बदले गए सात commands, screen की table में।
दो नए CIF commands याद रखिए।
ECCRC, e-KYC CIF बनाता है, या पुराने CIF को re-KYC से convert करता है।
ECMRC, Aadhaar authentication से e-KYC CIF में बदलाव करता है।
CASBAO और CTM commands में भी, Aadhaar वाले काम हैं।

तीन और commands, जो इसी lecture में आगे आते हैं।
Personalised cheque book की request का command, CPCBR।
ब्याज का सुधार HIARM से, और जहाँ ज़रूरी हो, उसके बाद HACINT।
इन कामों की permissions और controls, इनके मतलब का ही हिस्सा हैं।

और एक trap।
किसी command में verification का function है, इसलिए हर बार अलग checker चाहिए, ऐसा नहीं।
जो operation Aadhaar procedure में अपने-आप verify होता है, वहाँ अलग checker ज़रूरी नहीं।

## 4. Recap · Part 1 और 2

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
Finacle POSB के लिए है, और McCamish PLI और RPLI के लिए।
SOL ID office को पहचानती है, और CIF ID customer को।
Teller Cash ID 12 अंकों की: 8 अंकों की SOL ID, फिर 4 अंक।
HCCA से CIF merger, और HCRV से 360-degree view।
HFINRPT report बनाता है, और HPR बनी हुई report देता है।

## 5. Part 3 · Banking day का समापन, teller cash और reports

BOD मतलब Begin of Day।
EOD मतलब End of Day।
ये application के business day के, controlled stages हैं।
ये कर्मचारी के आने और जाने का समय नहीं।

हर लेनदेन, सही business day का होना चाहिए।
दिन बंद करने से पहले, लेनदेन, verification, cash और reports का तय काम पूरा होता है।
और teller cash balance, zero होना चाहिए।
वरना उस SOL का EOD नहीं हो सकता।
Zero का मतलब पैसा ग़ायब होना नहीं।
मतलब ये, कि cash का पूरा हिसाब हुआ, और वो तय cash व्यवस्था से transfer हुआ।

अब दिन बंद करने के तीन codes।
HISCOD, SOL के end-of-day काम से जुड़ा है।
CSMDAY, दिन के लेनदेन पूरे होने का निशान लगाता है।
SOL अपना day-end काम HISCOD और CSMDAY से कर ले, तो CBS-CPC, HSCOD चलवाता है।
तीनों अलग codes हैं।
छोटे सवाल में, HISCOD को office का EOD, और HSCOD को बड़ी closure process कहा जा सकता है।
Office के काम के लिए, पूरा क्रम और ज़िम्मेदारी याद रखिए।
Office का HISCOD और CSMDAY, फिर CPC का HSCOD।

अब APT में हिसाब से पहले, छह steps, screen पर।
HO और SO में CSMDAY, और BO में DREAM का Close Account, दिन के लेनदेन पूरे करते हैं।
इनके सफल होने के बाद, कोई लेनदेन नहीं।
फिर CBS data, API से APT में आता है।
और APT Day End से पहले, receipts और payments मिलाई जाती हैं।

API मतलब Application Programming Interface।
इससे दो applications, एक तय रास्ते से data लेते-देते हैं।
यहाँ API, Finacle का banking accounting data, APT में लाता है।
फिर भी staff जाँचता है, कि Daily Transaction Report में सही आँकड़े पहुँचे।

अब reports के दो environments, screen की table में।
Production, यानी live server: रोज़ के लेनदेन, और उसी दिन की reports।
MIS server: management information, और पूरे हो चुके पिछले दिनों की reports।
तो उसी दिन की report Production से, और पिछले दिनों की MIS से।

दोनों environments में, तीन GL IT 2.0 reports मिलती हैं, screen पर।
GL मतलब General Ledger।
Reports PDF या Excel में बनती हैं, और बनी हुई reports HPR से मिलती हैं।

अब दो centres, जिन्हें options अक्सर मिला देते हैं।
CPC मतलब Circle Processing Centre।
ये Finacle के काम में offices की मदद करता है, और पूरे Circle का EOD देखता है।
CPRC मतलब Centralized Processing and Reconciliation Centre, Chennai।
ये central accounting और reconciliation का काम करता है।
तो CPC हर Circle का, और CPRC Chennai में।

CPRC का accounting data, Data Centre बंद होने के बाद आता है।
इसलिए CPRC का DTR, अगले दिन देखा जा सकता है।
पर post office, अपने counter के लेनदेन, उसी दिन अपने DTR में देख सकता है।

## 6. Part 4 · Postal ATM, EMV card और interoperability

ATM मतलब Automated Teller Machine।
इससे नकद निकासी, balance enquiry, और दूसरे basic banking काम होते हैं।

विभाग का पहला ATM, Chennai के Thyagaraya Nagar Head Post Office में लगा।
27 February 2014 को, तब के Finance Minister P. Chidambaram ने इसका उद्घाटन किया।
31 December 2016 से, postal ATMs banks के साथ interoperable हैं।
यानी जुड़े network में, दोनों तरफ़ के eligible cards चलते हैं।
पर card की validity, network, balance, limits और charges, फिर भी लागू रहते हैं।

अब EMV।
EMV मतलब Europay, Mastercard और Visa।
ये वो संस्थाएँ हैं, जिनसे ये standard शुरू हुआ।
EMV card में एक chip होती है, यानी छोटा microprocessor।
ये chip, card की जानकारी रखती और बचाती है।
इससे card की copy और नकली card बनाना, सिर्फ magnetic stripe वाले card से ज़्यादा मुश्किल है।

PIN मतलब Personal Identification Number।
DoP के ATM card का PIN, 4 अंकों का है।
RBI के हिसाब से, ATM लेनदेन में PIN डालना ज़रूरी है, balance enquiry में भी।
PIN और OTP, किसी को मत बताइए।

पुराने magnetic stripe cards, 31 December 2018 तक, EMV Chip और PIN वाले cards से बदलने थे।
और 1 January 2019 से, EMV Chip और PIN वाला card ज़रूरी है।

यहाँ तीन चीज़ें अलग रखिए।
EMV chip, card की technology है।
PIN, cardholder की पहचान पक्की करता है।
और interoperability, जुड़े networks में लेनदेन की सुविधा है।

अब network के आँकड़े, तारीख के साथ।
1,000 postal ATMs का आँकड़ा, December 2020 और December 2024 की reports का है।
20 January 2026 की official घोषणा में, 887 revamped ATMs चालू होने की बात है।
Revamp का number याद रखिए: 887।
और 1,000 वाले आँकड़े को, बिना तारीख के आज की गिनती मत मानिए।

30 August 2022 से, postal ATMs का management IPPB के पास है।
IPPB की 2023–24 की report में, managed-service vendor AGS Transact Technologies Limited है।
पर उस अवधि का vendor, अपने-आप आज का vendor नहीं माना जाता।

Developer और support contractor भी अलग रखिए।
Finacle, Infosys ने बनाया और customise किया।
May 2025 में, Finacle CBS के resource support का 1 साल का extension, Alstonia Consulting LLP के साथ हुआ।
इससे Alstonia, Finacle का developer नहीं बन जाता।

## 7. Recap · Part 3 और 4

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
SOL के EOD से पहले, teller cash zero।
CSMDAY सफल होने के बाद, HO और SO में कोई लेनदेन नहीं।
Production में उसी दिन की reports, और MIS में पिछले दिनों की।
CPC Circle का centre है, और CPRC Chennai में।
EMV मतलब Europay, Mastercard और Visa; पहला postal ATM, Thyagaraya Nagar, Chennai।

## 8. Part 5 · NEFT, RTGS, sponsor bank और IFSC

ये हिस्सा, 2022 के SB Order 8 से है।
NEFT मतलब National Electronic Funds Transfer।
RTGS मतलब Real Time Gross Settlement।
दोनों, RBI के payment systems हैं, और साल भर 24 घंटे चलते हैं।

NEFT का मालिक और चलाने वाला, Reserve Bank of India है।
NEFT, लेनदेन को आधे-आधे घंटे के batches में process करता है।
ये credit-push system है, यानी पैसा भेजने वाला transfer शुरू करता है।

RTGS में, real time मतलब instruction मिलते ही process।
Gross settlement मतलब, हर transfer अलग से settle होता है।
दूसरे transfers के साथ घटा-जोड़ करके नहीं।
RBI की books में settlement, final और irrevocable है, यानी पलटा नहीं जाता।

फर्क, screen की table में।
RBI का minimum: NEFT में कोई नहीं, RTGS में ₹2,00,000।
RBI की ऊपरी सीमा, दोनों में कोई नहीं।
पर postal channel, अपनी कम ceiling लगा सकता है।

POSB के NEFT और RTGS का sponsor bank, India Post Payments Bank है।
DoP, sub-membership व्यवस्था से, eligible POSB खातों के transfer देता है।
Payment systems RBI चलाता है, और sponsorship IPPB देता है।
NEFT 18 May 2022 से, और RTGS 31 May 2022 से, एक अलग product के रूप में।

IFSC, 11 characters का code है, अक्षर और अंक मिलाकर।
DoP POSB के लेनदेन का, पूरे India का एक ही code है: IPOS0000DOP।
19 May 2022 के IPPB notice में, दो अलग IFSC हैं, screen पर।
Post Office Savings Account के लिए: IPOS0000DOP।
IPPB खाते के लिए: IPOS0000001।
आख़िर में DOP, तो POSB; आख़िर में 0000001, तो IPPB।

POSB और IPPB के account numbers, मिलते-जुलते दिख सकते हैं।
Credit, account number से होता है।
नाम सही हो, तब भी गलत account number ठीक नहीं होता।
Inward NEFT, eligible PPF और SSA खातों में भी आता है।
पर outward POSB NEFT के लिए, active Post Office Savings Account चाहिए।

## 9. Part 6 · NEFT के charges, limits और Mandate Form

Outward NEFT में, रास्ते से charge और रकम दोनों बदलते हैं।
Internet Banking या Mobile Banking से outward NEFT, free है।
Counter NEFT, post office के regular business hours में होता है।
उसके चार charge slabs, screen की table में, ₹2.50 से ₹25 तक, GST अलग।

Slab की सीमा पर, "से ऊपर" और "तक" ही जवाब तय करते हैं।
ठीक ₹1,00,000 का counter NEFT: ₹5 और GST।
₹1,00,001 का: अगला slab, ₹15 और GST।

अब limits, screen की दूसरी table में।
Counter पर एक लेनदेन: ₹1 से ₹15,00,000 तक।
Online, एक outward NEFT ₹2,00,000 तक।
दिन में 5 लेनदेन, और दिन का कुल ₹10,00,000।
रात 8 बजे से सुबह 8 बजे तक भी, online maximum ₹2,00,000।

Trap यहाँ है।
₹15,00,000 की ceiling, postal counter की limit है।
ये RBI की NEFT ceiling नहीं।

Counter पर form है, NEFT and RTGS Mandate Form; इसकी details screen पर।
Remitter, लेनदेन और लागू charges, दोनों को authorise करता है।
Staff, पाने वाले का account number और IFSC, ध्यान से जाँचता है।
Postal हिस्से में, UTR number और date stamp भी।
UTR, यानी Unique Transaction Reference, से transfer ढूँढा और मिलाया जाता है।

और एक नियम, form में ही लिखा है।
Customer ने NEFT या RTGS नहीं चुना, तो रकम देखी जाती है।
₹2,00,000 से कम हो, तो NEFT से।
₹2,00,000 या ज़्यादा हो, तो RTGS से, लागू charges के साथ।

## 10. Recap · Part 5 और 6

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
NEFT batches में चलता है; RTGS हर लेनदेन अलग, real time में।
Sponsor bank IPPB; POSB का IFSC IPOS0000DOP, और IPPB का IPOS0000001।
Counter NEFT, ₹1 से ₹15,00,000 तक।
Online NEFT free: एक बार में ₹2,00,000, दिन में 5 लेनदेन, कुल ₹10,00,000।
सेवा न चुनी हो: ₹2,00,000 से कम NEFT, ₹2,00,000 या ज़्यादा RTGS।

## 11. Part 7 · Internet Banking, Mobile Banking और online सेवाएँ

Internet Banking को e-Banking भी कहते हैं।
Mobile Banking को m-Banking।
इनसे customer, internet portal या mobile app से allowed banking सेवाएँ लेता है।

तीन तारीखें, screen की timeline पर।
DoP Internet Banking, 14 December 2018 से।
DoP Mobile Banking, 15 October 2019 से।
और 1 August 2021 से, RICT-CBS Branch Post Offices के eligible savings खातों को भी ATM, e-Banking और m-Banking।

Form है SB-ATM1।
ये ATM Card, Internet, Mobile और SMS Banking, चारों का एक ही service request form है।
इसमें customer की CIF ID, और primary account ID, अलग-अलग लिखी जाती हैं।
Card का hot-listing या closure, और eligible secondary खाते जोड़ना भी, इसी form से।

Internet Banking की छह शर्तें, screen पर।
खाता, valid और active Single या Joint B Savings Account हो।
बाकी पाँच: पूरा KYC, active DoP card, mobile number, email और PAN।
DoP Mobile Banking के लिए, Internet Banking ज़रूरी है।
ये शर्त DoP की सेवा की है।
IPPB के अलग mobile app पर, इसे अपने-आप मत लगाइए।

Internet Banking की customer ID, passbook के पहले page पर छपी CIF ID है।
SB account number नहीं।

Office request process कर दे, तो registered mobile पर SMS आता है।
Activation, अगले working day से।
Staff, CIF level पर KYC, signature और photo जाँचकर update करता है।
Signature या photo न हो, तो नया KYC लेकर upload।

अब MIS और SCSS की तीन online सेवाएँ, screen की table में।
MIS का closure या allowed pre-closure: 20 April 2024 से।
SCSS का closure, pre-closure और extension: 17 August 2024 से।

Closure का पैसा, linked Post Office Savings Account में आता है।
Authentication से पहले, system net रकम और penalty दिखाता है।
SCSS extension में, बढ़ी हुई maturity date, rate, और नया quarterly interest दिखता है।
Request, transaction password से पक्की होती है।
Online हो, तब भी scheme की शर्तें और कटौतियाँ वही रहती हैं।

Internet Banking के और काम।
Allowed RD और TD खोलना और बंद करना, transfers, और eligible PPF निकासी।
खातों की enquiry, और cheque की stop-payment request।
हर scheme में सुविधा अलग है।
NSC और KVP का online closure, सिर्फ उस तारीख को या उसके बाद जारी eligible records का।

अब interest certificate।
Interest certificate, तय अवधि के ब्याज की जानकारी देता है।
ये passbook या आम statement से अलग है।
Office में ये, Finacle के CINTC से बनता है।
30 April 2025 से, Internet Banking customer इसे खुद download कर सकता है।
पिछले financial year का, और चालू financial year का।
Internet Banking के Accounts वाले हिस्से में।
ये 2025 के SB Order 8 से है।

Financial year, 1 April से 31 March तक।
Example: October 2026 में, चालू financial year 2026–27 है, और पिछला 2025–26।

अब nomination, 2026 के SB Order 4 से।
4 May 2026 से, nominee Internet Banking पर जोड़ा, बदला या हटाया जा सकता है।
ये physical form वाले nomination के बराबर valid है, system records के अनुसार।

अब सही जानकारी, और सही reporting।
Counter Assistant और Supervisor, depositors का क्रम, PAN, Aadhaar और KYC, form और documents के हिसाब से ही दर्ज करते हैं।
पहला और दूसरा depositor उलट गए, तो नाम सही होकर भी, tax reporting गलत होती है।
ब्याज, गलत PAN पर चला जाता है; PAN की typing गलती से भी यही होता है।

Minor बालिग हो जाए, तो दो जगह बदलाव।
Customer record में CMRC से, और account modification में भी।
सिर्फ एक बदला, तो ब्याज guardian के PAN पर report हो सकता है।

CPRC Chennai ने, financial year 2023–24 के लिए, SFT-004, SFT-005 और SFT-016 centrally report किए।
SFT मतलब Statement of Financial Transactions।
इसीलिए Finacle में सही source data ज़रूरी है।

## 12. Part 8 · Personalised cheque book

PCB मतलब Personalised Cheque Book।
इस पर नाम, account number, और DoP का IFSC पहले से छपे होते हैं।
ये 8 May 2026 से मिलती है।
Instant Cheque Book, counter पर मिलती रहती है।

PCB, खाताधारक के आख़िरी updated पते पर भेजी जाती है।
Joint खाते में, primary holder के पते पर।
Delivery free है, पर cheque जारी करने के charges लग सकते हैं।

Request form, revised SB/CQE-4।
Counter assistant, signature को record में या Finacle में रखे specimen से मिलाता है।
मेल न खाए, तो depositor re-e-KYC करवाए।
Finacle का command, CPCBR।
इसमें Add, Modify, Verify, Cancel और Inquire, Counter PA और Supervisor के roles के हिसाब से।

अब आठ शर्तें, screen पर।
इनमें ₹500 का minimum balance, और charged book का पैसा, दो अलग शर्तें गिनी जाती हैं।
Charged 10-leaf book हो, तो ₹500 minimum balance, ₹20 issuance charge, और GST, तीनों का पैसा।
और primary holder के CIF से, mobile number जुड़ा हो।

एक book में आम तौर पर 10 leaves।
Calendar year की पहली 10 leaves free, फिर ₹2 प्रति leaf, और GST।
तो delivery free है, पर हर leaf free नहीं।

पिछली request की book छपकर dispatch न हो, तब तक नई PCB या instant book की request नहीं।
Processing के दौरान, primary holder का पता ECCRC Re-KYC, ECMRC और CMRC से नहीं बदलता।
और PCB request pending हो, तो HICHB, instant cheque देना रोकता है।

Supervisor, दिन की सारी requests, CPCBR से, SOL EOD से पहले verify करता है।
Verify होने पर, submission और service charge का SMS जाता है।

अब छपाई।
EOD पर, सारी requests SFTP से printing vendor को जाती हैं।
SFTP मतलब Secure File Transfer Protocol।
Vendor की response file, Finacle में consume होती है।
Cheque numbers, अपने-आप खाते से जुड़ते हैं, और HCHBM से दिखते हैं।

Dispatch के दो offices: Kalkaji Head Post Office, New Delhi, और Tambaram BPC, Chennai।
Books Speed Post से जाती हैं; postage DoP देता है, और sender में खाते वाला post office।
Response consume होने तक, request VERIFIED रहती है।
छपाई और dispatch के बाद, online status COMPLETED दिख सकता है।
Personalized Cheque Book Report, Production और MIS दोनों में है।

न पहुँची book, खाते वाले post office लौटती है।
Postmaster उसे 45 दिन safe रखता है, register के साथ।
फिर बची leaves, Finacle में SPOILED marked होकर, disposal के लिए SBCO जाती हैं।

18 July 2026 से, active Internet Banking वाला customer, PCB online माँग सकता है।
Details जाँचकर, वो transaction password से पक्का करता है, और reference ID पाता है।
Cyber receipt भी बन सकती है।
Status enquiry में, dispatch date और Speed Post article number।
तो PCB की request counter और Internet Banking, दोनों से; Instant book, सिर्फ counter पर।

## 13. Recap · Part 7 और 8

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
Internet Banking की customer ID, passbook पर छपी CIF ID है।
MIS का online closure; SCSS का online closure और extension।
Interest certificate online, चालू और पिछले financial year का; office में CINTC से।
PCB: form SB/CQE-4, command CPCBR, और SOL EOD से पहले verify।
साल की पहली 10 leaves free; न पहुँची book, 45 दिन safe।

## 14. Part 9 · IPPB के digital channels

IPPB का mobile app, IPPB खातों के लिए है।
ये POSB खातों वाली DoP Mobile Banking से अलग है।
IPPB खाता और POSA link हों, तब भी दोनों एक खाता नहीं बनते।

IPPB mobile की सेवाएँ, screen की list में, तीन groups में।
खाते की जानकारी और transfers, bills और recharge, और postal payments और UPI।
इनमें linked POSA के पैसे की sweep सेवा भी है।

Registration में, account number, Customer ID या CIF, date of birth, और security checks।
फिर MPIN, और OTP से पक्का।
MPIN मतलब mobile banking का Personal Identification Number।
OTP मतलब One Time Password।

IMPS मतलब Immediate Payment Service।
UPI मतलब Unified Payments Interface।
IPPB से पैसा भेजने के चार रास्ते: IMPS, NEFT, RTGS और UPI।
हर एक की, अपनी शर्तें और limits।

अब SMS Banking।
दो numbers: 9910228664 और 7669034700।
Message, savings या current खाते से जुड़े registered mobile से ही भेजना है।
सात keywords, screen की table में।
पाँच registration और खाते के लिए, और दो virtual debit card के लिए।
दो सबसे ज़रूरी: BAL से balance, और MINI से mini statement।
GETCIF के बाद space, फिर date of birth, DDMMYYYY में।
जैसे 18 December 2002 की जन्मतिथि हो, तो GETCIF 18122002।
Card वाले keywords, BLOCKCARD और STOP RENEWAL हैं।
Auto-renewal रोकने का message, bank के बताए समय में भेजना है।

Missed-call Banking के छह numbers, screen की table में।
Registration, balance enquiry और mini statement; हर काम के दो numbers।
Call, खाते से जुड़े mobile से।
सारे numbers चालू हैं।
SMS और missed-call banking में, internet की ज़रूरत नहीं।

अब Phone Banking: 155299।
IVR मतलब Interactive Voice Response।
इसमें caller, automated आवाज़ वाले system से बात करता है।
Agent वाली call में, phone-banking officer बात करता है।
IVR 13 भाषाओं में है, और agent वाली सेवा 8 भाषाओं में।
Agent सेवा को 13 भाषाओं तक ले जाने की योजना है।
योजना को, शुरू हो चुकी सेवा मत मानिए।

Phone Banking से क्या मिलता है?
खाते और products की जानकारी, balance और लेनदेन की details, और आख़िरी 5 लेनदेन।
Statement request, सवालों का हल, शिकायत, और कुछ service requests, जैसे doorstep सेवा book करना।
Phone पर enquiry, किसी banking instrument को देना या पहुँचाना नहीं है।

## 15. Part 10 · IPPB–POSA linkage, sweep और AePS

POSA मतलब Post Office Savings Account, और IPPB एक अलग payments bank है।
Eligible POSA, IPPB savings account से link हो, तो दोनों के बीच पैसा चल सकता है।
Linkage के लिए active individual POSA चाहिए, और POSA passbook दिखानी होती है।
IPPB के Digital Savings Account को linkage, eligible savings account में conversion के बाद ही।
दोनों खाते, अपना अलग balance और record रखते हैं।

Sweep की दिशा, screen की table में।
Sweep-out: IPPB खाते से linked POSA में।
Sweep-in: linked POSA से IPPB खाते में।

दिन के अंत में IPPB balance ₹2,00,000 से ज़्यादा हो, तो ऊपर का पैसा linked POSA में जाता है।
Customer, IPPB का पूरा available balance भी POSA में भेज सकता है, शर्तों के साथ।
POSA में, balance की कोई ऊपरी सीमा नहीं।
POSA में minimum शुरुआती जमा ₹500, और ब्याज 4% सालाना।
कोई fixed maturity या lock-in नहीं।
इन्हें IPPB की balance वाली पाबंदी से मत मिलाइए।

Sweep के समय और शर्तें, पाँच, screen पर।
Sweep-in, Bank Begin of Day से रात 11 बजे तक; sweep-out, 24 घंटे।
Linkage के बाद पहले 3 दिन, sweep-in की कुल सीमा ₹50,000।
Sweep पर कोई अलग charge नहीं, और निकासी की कोई minimum रकम नहीं।
App के single sign-on से, जुड़े खातों का balance दिखता है।

अब AePS।
AePS मतलब Aadhaar Enabled Payment System।
इससे Aadhaar से जुड़े खाते में, authentication से लेनदेन होता है।
IPPB की Aadhaar ATM सेवा, Aadhaar और biometric से चलती है, debit card और PIN से नहीं।

दो bank, दो काम।
Issuer bank, वो bank जिसमें customer का Aadhaar-seeded खाता है।
Acquirer bank, वो जो terminal या service point देता है, जहाँ लेनदेन हुआ।
तो terminal वाला bank, और खाते वाला bank, एक होना ज़रूरी नहीं।

APBS मतलब Aadhaar Payment Bridge System।
ये Aadhaar से benefit payments पहुँचाने से जुड़ा है।
DBT मतलब Direct Benefit Transfer।
Benefit का credit आना एक बात है, और पैसा निकालने की authentication, दूसरी।

IPPB QR card, scan होने वाले code से खाते को पहचानता है।
इसमें OTP authentication, और मान्य पहचान document की जाँच होती है।
ये IPPB counters, apps और merchants पर चलता है।
QR card, आम ATM debit card नहीं है।

Domestic Money Transfer मतलब, देश के अंदर पैसा भेजना।
Walk-in customer के लिए, cash से खाते में पैसा भेजने की सेवा है।
जिसका IPPB खाता नहीं, वो भी किसी beneficiary खाते में cash भेज सकता है, शर्तों के साथ।
ये, अपने ही दो खातों के बीच transfer से अलग है।

## 16. Recap · Part 9 और 10

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
SMS Banking: BAL से balance, MINI से mini statement; GETCIF के साथ DDMMYYYY।
Phone Banking 155299; IVR 13 भाषाएँ, agent सेवा 8।
Sweep-out IPPB से POSA; sweep-in POSA से IPPB।
दिन के अंत में ₹2,00,000 से ऊपर, POSA में; पहले 3 दिन sweep-in ₹50,000 तक।
AePS मतलब Aadhaar Enabled Payment System; QR card, scan होने वाले code से खाता पहचानता है।

## 17. Part 11 · e-KYC: सहमति, जानकारी और सही CIF

ये हिस्सा, 2025 के SB Order 1 से है।
KYC मतलब Know Your Customer।
e-KYC में, electronic पहचान जानकारी और authentication से, customer की पहचान का तय process पूरा होता है।
Postal process में, Aadhaar biometric authentication, UIDAI से जानकारी लाता है।
UIDAI मतलब Unique Identification Authority of India।
CIDR मतलब Central Identities Data Repository।

e-KYC का pilot, 26 November 2024 को शुरू हुआ।
12 Head Post Offices और 2 Sub Post Offices में।
Departmental Post Offices में देशभर, 6 January 2025 से।

Phase I के पाँच काम, screen पर।
इनमें eligible Single Individual Adult POSA खोलना भी है, Basic Savings Account समेत।
Minor का e-KYC CIF बनाना, Phase I में नहीं था।

Designated PA, सहमति customer की local भाषा में समझाता है।
सहमति form SB-eKYC-1, और जहाँ ज़रूरी हो, खाता खोलने का form SB-eKYC-AOF।
e-KYC की सहमति, customer की अपनी मर्ज़ी से होनी चाहिए।

सफल authentication के बाद, UIDAI से छह चीज़ें आती हैं, screen पर।
नाम, care-of name, date of birth, gender, PIN Code के साथ पता, और photo।
Care-of name, जैसे पिता या पति का नाम।
ये जानकारी, आम तौर पर edit नहीं होती।
Counter पर एक छूट है: care-of name न आए, तो उसे भरा जा सकता है।

ज़रूरी जानकारी अधूरी हो, जैसे अधूरी date of birth, तो उस response से CIF नहीं बनता।
Customer Aadhaar ठीक करवाए; तब तक paper वाला process खुला है।

Aadhaar की photo पुरानी हो, तो customer सहमति form के साथ, नई passport-size photo दे सकता है।
PAN दिया हो, तो PA उसे validate करता है।
Occupation, income और tax status जैसी बाकी जानकारी, PA customer से लेकर भरता है।

DEDUPE, Aadhaar, PAN या mobile से, पहले से बने customer records ढूँढता है।
एक Aadhaar, एक ही CIF से जुड़ा रहे; कई CIFs से जुड़ा मिले, तो पहले सुधार।
पुराना non-e-KYC CIF मिले, तो PA नया record नहीं बनाता; re-KYC करता है।
पहले SB-eKYC-1 लेता है, और Finacle में पहले से मौजूद signature मिलाता है।

Re-KYC में, नाम और gender का मिलान 80% से ज़्यादा होना चाहिए।
ठीक 80% काफ़ी नहीं; 80% से ऊपर।
मिलान कम हो, तो customer Aadhaar ठीक करवाए।
Conversion के बाद record e-KYC बन जाता है, पर CIF ID वही रहती है।

PA, CIF number सहमति form पर लिखकर sign करता है।
Supervisor, ECMRC enquiry से CIF जाँचता है, और form पर sign करता है।
System अपने-आप verify करे, तब भी ये document वाली जाँच होती है।

अब e-KYC CIF में बदलाव।
इसके लिए customer की मौजूदगी, और ECMRC से Aadhaar authentication।
Aadhaar वाले fields बदलने हों, तो re-KYC से नई जानकारी लाई जाती है।
बाकी allowed बदलाव, customer की request पर।
जैसे no-PAN declaration की जगह PAN, DBT mandate, और e-Banking या m-Banking चालू करना।
No-PAN declaration का तय form, Form 97 है।
जब तक Finacle में Form 97 नहीं आता, Form 60 वाली मौजूदा सुविधा और तरीका चलता है।
PA, submit करने से पहले, बदलाव customer को समझाता है।
और DBT mandate, उसी post office में रहता है।

## 18. Part 12 · Aadhaar लेनदेन और voucher की सीमाएँ

Aadhaar authentication, लेनदेन पक्का करने का तरीका बदलता है।
Scheme की पात्रता, जमा, loan, निकासी या balance के नियम, नहीं हटाता।

Eligible e-KYC customer, Aadhaar या allowed paper process, कोई भी चुन सकता है।
Paper लेनदेन के लिए, signature Finacle में होना चाहिए।
Depositor के अलावा कोई और जमा करे, तो paper पर, pay-in-slip के साथ।

Biometric transfer में, debit वाला खाता e-KYC की शर्तें पूरी करे।
Credit वाला खाता, e-KYC customer का हो या non-e-KYC का, चलेगा।
Aadhaar वाले लेनदेन, ledger में सीधे post होते हैं, अलग checker verification के बिना।

अब POSA में, voucher कब नहीं लगता।
Aadhaar authentication वाली जमा: रकम कोई भी हो, pay-in-slip नहीं।
Aadhaar authentication वाली POSA निकासी: ₹20,000 या कम, तो withdrawal voucher नहीं।
ये सीमा, 28 April 2026 के, 2026 के SB Order 3 से है।
इससे ऊपर की निकासी, paper process से।

23 April 2025 से, Aadhaar से MIS, TD, KVP और NSC खाते खुलते हैं।
Single Individual Adult के, e-KYC CIF से।
इसमें दो biometric होते हैं।
पहला, details भरने से पहले, सहमति के लिए।
दूसरा, final submission से पहले।
शुरुआती जमा कितनी भी हो, अलग pay-in-slip नहीं।
SB-eKYC-AOF में लिखी रकम, जमा मानी जाती है।

पैसा depositor के POSA से आए, तो वो POSA Single या Joint B होना चाहिए।
उस biometric transfer में, SB-7 नहीं लिया जाता।
ये लेनदेन, POSA debit समेत, EKYC Long Book Detailed Report में आते हैं।

27 June 2025 से, RD और PPF के छह काम e-KYC से, screen पर।
खाता खोलना, जमा, loan खाता खोलना, loan देना, PPF की allowed निकासी, और loan चुकाना।
इनमें authenticated credit और debit पर, voucher नहीं, रकम कोई भी हो।
पर loan या निकासी कितनी हो, वो scheme ही तय करती है।
RD और PPF के खाते या loan खोलने में भी, वही दो biometric।
शुरुआती जमा, SB-eKYC-AOF में लिखी रकम।
Single या Joint B POSA से RD खोलने के transfer में, SB-7 नहीं।

Paper वाला रास्ता बना रहता है।
और ये orders, हर खाता बंद करने, हर transfer, या हर बदलाव की biometric इजाज़त नहीं देते।
Voucher-free का मतलब, असीमित निकासी, या खाते की जाँच और scheme के नियमों से छूट नहीं।

## 19. Part 13 · e-KYC के records, गोपनीयता और reports

Paperless KYC का मतलब, ये नहीं कि कोई form नहीं रखा जाता।
सहमति form, और ज़रूरी account-opening या service-request documents, process का हिस्सा हैं।

हर official document में, Aadhaar के पहले 8 अंक छिपे, और सिर्फ आख़िरी 4 दिखें।
पुराने AOF, KYC forms और copies में पूरा number हो, तो Postmaster उसे भी mask करवाता है।

खाता खोलते समय, PA SB-eKYC-AOF जाँचता है, और scheme की जानकारी भरता है।
फिर details customer को समझाकर, पुष्टि लेता है।
Eligible Aadhaar POSA, अपने-आप खुलकर verify हो जाता है।
Supervisor, enquiry से खाता जाँचता है, और जानकारी देखकर passbook attest करता है।

SB-eKYC-AOF में एक नियम है।
सभी खातों में मिलाकर निवेश या balance ₹10,00,000 या ज़्यादा हो, तो पैसे के source का document।
e-KYC से, ये शर्त नहीं हटती।

अब records कहाँ जाते हैं, और कितने समय रहते हैं, screen की table में।
दिन के SB-eKYC-1 forms, day-end पर अलग bundle में, CBS-CPC को।
CPC, form पर लगा signature और photo, उसी दिन scan करके CIF से जोड़ता है।
Physical सहमति forms, guard file में हमेशा के लिए।
Scanned forms, submission से 7 साल।
DBT mandate form, उसी post office में, submission से 10 साल।

UIDAI से आई photo, Finacle में upload होती है।
पर specimen signature scan करना, फिर भी ज़रूरी है।
ताकि eligible paper लेनदेन भी हो सके।

अब reports।
HFINRPT से, EKYC Long Book Detailed Report मिलती है।
Aadhaar लेनदेन के totals, Long Book Consolidation Report में आते हैं।
SBCO के PAs, हर SOL के लिए तीन reports बनाते हैं, screen पर।
उनकी PDF copies, उस तारीख के folder में रखते हैं।

Long Book Consolidation Report BRN के debit और credit totals मिलाते समय, ध्यान दीजिए।
आम detailed report के साथ, e-KYC detailed report के totals भी जोड़िए।
वरना सही Aadhaar लेनदेन भी, ग़ायब दिख सकते हैं।

e-KYC, technology से चलने वाला process है।
इससे कोई नया तरह का financial लेनदेन, या अलग accounting system नहीं बनता।
Reports से SBCO, और inspecting या visiting अधिकारी, Aadhaar वाले कामों पर नज़र रखते हैं।

Technical गड़बड़ी दिखे, तो post office DoP Service Desk पर ticket डालता है, पूरी error details के साथ।
Service-desk ticket, application की problem दर्ज करता है।
ये customer की banking शिकायत से अलग है।

## 20. Recap · Part 11 से 13

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
e-KYC pilot, 12 HOs और 2 SOs में; सहमति form SB-eKYC-1।
ECCRC से CIF बनाना या convert करना, ECMRC से बदलाव; re-KYC में CIF ID वही।
Re-KYC में नाम और gender का मिलान, 80% से ज़्यादा।
POSA में Aadhaar निकासी ₹20,000 तक, बिना voucher।
Aadhaar के पहले 8 अंक masked; scanned सहमति forms 7 साल, DBT mandate 10 साल।

## 21. Part 14 · BO में e-KYC और DREAM

DREAM मतलब Digital Rural Enterprise Application for Mobiles।
2026 के SB Order 6 से, 22 June 2026 से, Branch Post Offices में तय e-KYC काम शुरू हुए।
साथ में, Aadhaar वाली POSB interoperability।
शुरुआती काम तीन: पुराने CIF का conversion, POSA, RD और SSA में जमा, और POSA से निकासी।

सीमाएँ, screen की table में।
Aadhaar वाली जमा: एक खाते में, एक दिन में ₹50,000 तक।
Aadhaar वाली POSA निकासी: एक खाते में, एक दिन में ₹20,000 तक।
ये सिर्फ eligible Single-type खातों में; joint और minor-type खातों में नहीं।

Aadhaar वाला eligible लेनदेन, BO किसी भी post office के खाते में कर सकता है।
बिना Aadhaar वाला लेनदेन, सिर्फ उसी BO के खातों में।

Conversion के लिए, CIF से Aadhaar और mobile number, दोनों जुड़े हों।
कमी हो, तो BPM request लेकर, सुधार के लिए Account Office भेजता है।
Conversion के बाद भी CIF ID वही, और आई हुई जानकारी BO में edit नहीं होती।
1 September 2026 से, बिना linked mobile वाले खाते में, DREAM से कोई लेनदेन नहीं।

पता या PAN बदलवाना, DBT mandate, या e-Banking और m-Banking चालू करवाना हो, तो customer Account Office जाता है।
यहाँ भी no-PAN declaration का form 97 है, और Finacle में आने तक Form 60 वाला तरीका।

अब लेनदेन के सात controls, screen पर।
बड़ी रकम में, paper application और Account Office की मंज़ूरी।
Paper लेनदेन में, Transaction ID, form के ऊपर दाएँ कोने में।
Network error के बाद, दोबारा करने से पहले status देखिए, ताकि duplicate न बने।
और दिन का DTR बनाने से पहले, pending लेनदेन का status check।

BO में खाता खोलना और बंद करना, मौजूदा account-office process से ही होता है।
ये e-KYC सुविधा, BO में biometric opening और closure की आम इजाज़त नहीं।
e-KYC CIF से नया खाता, तो SB-eKYC-AOF।
नए joint खाते में किसी का CIF non-e-KYC हो, तो regular SB-AOF।

BPM, paper vouchers को DTR से मिलाकर, BO Daily Account और BO Journal के साथ Account Office भेजता है।
Account Office, BO के लेनदेन Finacle reports से मिलाकर, सही accounting पक्की करता है।
Reports HFINRPT से: EKYC Long Book Consolidation और Detailed Report, SDP and AO।
ये Today और Previous Day के लिए, Production और MIS में मिलती हैं।

## 22. Part 15 · CBS लेनदेन का हिसाब कहाँ होता है

Customer का ledger, और office का daily हिसाब, अलग सवालों के जवाब देते हैं।
Ledger, खाते के लेनदेन और balance दिखाता है।
DTR, यानी Daily Transaction Report, किसी office को मिली accounting entries दिखाता है।
एक लेनदेन customer के खाते पर असर डाले, पर उसका हिसाब CPRC में हो, ऐसा हो सकता है।

15 May 2025 से, counter के POSB लेनदेन, Transaction SOL पर गिने जाते हैं।
Example: Chennai GPO के खाते में, New Delhi GPO पर जमा।
हिसाब, New Delhi GPO में।
तो counter का हिसाब Transaction SOL पर, और तय automatic और दूसरे channels वाले, CPRC Chennai में।
APT, office का data API से लेता है।

CPRC में गिने जाने वाले दस groups, screen की list में।
इन्हें तीन तरह से देखिए।
Digital channels, जैसे Internet और Mobile Banking, और ATM।
Automatic लेनदेन, जैसे standing instructions और NACH।
और ब्याज और tax, जैसे HIARM के सुधार और TDS।

NACH मतलब National Automated Clearing House।
ECS मतलब Electronic Clearing Service।
Standing instruction, customer का वो निर्देश है, जिससे तय लेनदेन बार-बार या अपने-आप होते हैं।
जैसे scheme का ब्याज credit, या SB से RD में transfer।

अब आठ ख़ास cases, screen की table में।
तीन पर ध्यान।
Counter पर maturity का पैसा, दूसरे SOL के SB खाते में जाए: दोनों legs, शुरू करने वाले SOL पर।
NSC और KVP की maturity, ब्याज समेत: शुरू करने वाले SOL पर, भुगतान की तारीख को।
और cash certificates का accrual-interest accounting, 1 April 2025 से बंद।
बाकी पाँच cases भी table में हैं, उन्हें एक बार पढ़ लीजिए।

अब TDS।
1 December 2025 से, POSB का TDS, CPRC में report और account होता है।
चार चीज़ों पर: ब्याज, authorised agents का commission, NSS निकासी, और cash निकासी।
Counter और agent-commission की TDS entries, office accounting के लिए अपने-आप उलट जाती हैं।
और RSAO-POSB IT TDS से adjust होती हैं।

Finacle के आँकड़े दोहराने के लिए, POSB या TDS लेनदेन APT में हाथ से मत डालिए।
TDS return, DTR, Cash Book या Cash Account में असल में गिनी रकम से भरा जाता है।
सिर्फ Finacle की TDS report से नहीं।
गलत duplicate returns, सुधारने होते हैं।
CPRC, अपने भरे returns का Form 16A बनाता है, और HOs को email करता है, deductees तक पहुँचाने के लिए।

आख़िर में HRMS, यानी Human Resources Management System।
POSB interface से salary, pension और claims का नया हिसाब, 29 July 2026 से।
ये 2026 के SB Order 10 में है, जो 3 September 2026 को जारी हुआ।
Entries, screen की table में।
तो HRMS वाला POSB credit, और RSAO HR to CBS Payments, CPRC Chennai में गिने जाते हैं।

## 23. Recap · Part 14 और 15

आगे बढ़ने से पहले, ऊपर के topic की ज़रूरी बातें एक बार दोहरा लेते हैं।
BO में Aadhaar जमा ₹50,000, और निकासी ₹20,000, एक खाते में एक दिन।
BO का Aadhaar लेनदेन किसी भी office के खाते में; paper वाला सिर्फ उसी BO में।
बिना linked mobile वाले खाते में, DREAM लेनदेन नहीं।
Counter का हिसाब Transaction SOL पर; digital और automatic का CPRC Chennai में।
POSB का TDS, CPRC में।

## 24. Part 16 · रोज़ का मिलान, mismatch और SBCO

ये हिस्सा, 2026 के SB Order 9 से है।
Reconciliation मतलब, records मिलाना, अंतर ढूँढना, और सुधार ठीक से दर्ज करना।
System का बना DTR भी, Finacle के असल लेनदेन से मिलाना होता है।
Automation से, ये duty नहीं हटती।

BO में BPM, Close Account से पहले, pending लेनदेन update करता है, जब तक कोई न बचे।
फिर DTR में देखता है, कि सारे CBS लेनदेन उसमें, और BO Daily Account यानी BODA में, आ गए हैं।
HO और SO में, POSB लेनदेन Finacle में, Day Begin और CSMDAY के बीच।
POSB-CBS लेनदेन का सीधा हिसाब APT में नहीं होता।
और cheque payments में ध्यान, ताकि APT में duplicate entry न बने।

अब mismatch।
Technical गड़बड़ी से कोई सही CBS लेनदेन, daily accounting data से छूट जाए।
तो वो CBS Receipt Mismatch, या CBS Payment Mismatch head में जाता है।
Example: receipts ₹5,000 कम हैं, और payments ₹2,000 कम।
तो CBS Receipt Mismatch ₹5,000, और CBS Payment Mismatch ₹2,000।
सिर्फ net ₹3,000 लिखना गलत; cash-in-hand का आँकड़ा भी इनकी जगह नहीं लेता।
नीचे का office, ये entries BODA या SODA में, Account Office को बताता है।
Account Office, इन्हें APT के Sub Accounts Module में, सही account codes में डालता है।

Mismatch entry न हो, फिर भी daily account Finacle से न मिले।
तो Account Office, Error Book entry करके, BPM या SPM से वजह माँगता है।
नीचे का office वजह बताकर, छूटा लेनदेन तुरंत हिसाब में लाता है।
बार-बार गलती हो, तो Divisional Head को जाँच के लिए report।

SBCO, HO की SOL ID से, पिछले दिन की GL IT 2.0 Report GL Wise बनाता है।
उसे HO Cash Book से, हर account code पर, हर दिन मिलाता है।
अंतर हो, तो HO SET ID से consolidated report लेकर, गड़बड़ी का source ढूँढता है।
सब CBS Daily Discrepancy Reconciliation Register में दर्ज होता है, जो हमेशा के लिए रखा जाता है।
हर financial year के अंत में ये बंद होता है, और serial number फिर 1 से।
Discrepancy तभी settle होती है, जब SBCO सुधार verify कर ले; सिर्फ explanation काफ़ी नहीं।

महीने की reconciliation report, PAO को, अगले महीने की 4 तारीख तक, तय formats में।
उस पर SBCO In-charge और HO Postmaster, दोनों sign करते हैं।
महीने के मिलान का formula, screen के card पर है।
CBS Reports Team का monthly data, SFTP पर ज़्यादा से ज़्यादा 3 महीने रहता है।
इसलिए SBCO In-charge, उसे हर महीने download करता है।
Postmaster, SBCO को Cash Books, और HO, SO और BO के ज़रूरी accounts देता है।
निगरानी: BOs और SOs की Sub Divisional Office, और HOs और SBCOs की Divisional Office।
और पुराने POSB लेनदेन भी, SOP से verify करके, PAO को report भेजी जाती है।

## 25. Part 17 · HIARM: ब्याज का सुधार

HIARM मतलब Interest Adjustment Register Maintenance।
ये सात तरह के खातों में, ब्याज के authorised सुधार के लिए है; list screen पर।
Principal, HIARM से नहीं बदला जाता।
HIARM, सिर्फ असली सुधार के लिए है; रोज़ इस्तेमाल का रास्ता नहीं।

29 September 2026 के, 2026 के SB Order 11 से, Maker और Checker अलग हैं।
Maker, HO का SBCO Supervisor; Checker, उस Circle CPC का Supervisor।

सुधार से पहले, लिखित मंज़ूरी।
आम तौर पर, Head Postmaster का प्रस्ताव, और Divisional Head की मंज़ूरी।
Gazetted Head Office के अपने खातों में, वहीं के Gazetted अधिकारी मंज़ूरी दे सकते हैं; छह पद screen पर।
पर ये छूट, उसके नीचे के SOs के खातों पर नहीं।
Entry का दायरा अलग बात है।
Maker, उस HO और उसके नीचे के offices, दोनों के खातों की entry करता है।
उसका user, HO SOL ID से mapped होता है, और वो Add, Modify और Inquire कर सकता है।
Checker, Inquire और Verify कर सकता है; Modify या Delete नहीं।

System की सीमा, ₹5,00,000।
इससे ज़्यादा हो, तो सीमा में छूट के लिए, मंज़ूरी के साथ CPRC Chennai को।
तारीख, MIS और SCSS में सिर्फ Begin of Day।
SBA-type savings खातों में, Begin of Day, या पिछले financial year का 31 March।
Checker का verification, HO की request मिलने से 3 दिन के अंदर।

Verification के बाद, Circle CBS-CPC, जहाँ लागू हो, HACINT चलाता है।
POSA, PPF, SSA, NSS-87 और NSS-92 के SBA-type खातों में, HACINT ज़रूरी है।
Ledger में सुधार, HACINT सफल होने के बाद ही आता है।
Ledger में ये, Consolidated Interest Payment के नाम से दिखता है।
सारे ब्योरे, काम पूरा होने से 5 साल रखे जाते हैं।

Reports, HFINRPT से: Maker की report HO SET ID से, और Checker की Circle SET ID से।
System के छह error messages, screen की table में।
जैसे सीमा से ज़्यादा रकम, या खाते पर पहले से बिना verify record।

## 26. Part 18 · शिकायत के numbers, card की सुरक्षा और ज़रूरी फ़र्क

शिकायत जल्दी सही team तक पहुँचे, इसके लिए पहले देखिए।
मामला DoP POSB का है, IPPB का, या आम postal सेवा का।
इनके numbers, आपस में बदले नहीं जा सकते।

चार numbers, screen की table में।
India Post का आम customer care: 1800 266 6868, toll-free।
DoP का ATM या debit card helpline, जो SB-ATM1 form पर है: 1800 425 2440।
IPPB के सवाल और शिकायत: 155299 या 033-22029000; इन पर telecom plan के charges लगते हैं।
IPPB में अनजाना लेनदेन, या debit card block करना: 1800 8899 860, toll-free।
तो हर banking number toll-free नहीं।

Internet Banking और Mobile Banking के लिए, India Post की आम helpline है।
उसका IVRS, 24 घंटे चलता है, रविवार को भी।

Banking शिकायत में, ये बातें लिखी जाएँ।
खाता और सेवा, लेनदेन की तारीख, रकम, transaction reference, और problem।
Staff, पावती या complaint reference संभालकर रखे।
ATM या card की शिकायत, Finacle की technical ticket से अलग है।

अब card की सुरक्षा।
Card, PIN, OTP और banking passwords सुरक्षित रखिए।
ATM card, किसी और को नहीं दिया जा सकता।
खो जाए, तो तुरंत किसी official channel से, या DoP branch से block।
जुड़ा खाता बंद करके card लौटाना हो, तो लिखित application, और card जमा।
Card, छपे expiry महीने के आख़िरी दिन तक valid है।
Card की validity, खाते की स्थिति या किसी channel की सुविधा से अलग बात है।

आख़िर में दस जोड़ियाँ, जो गलत जवाब से बचाती हैं, screen पर।
इनमें से हर एक, इस lecture में आ चुकी है।
दो को फिर से सुनिए।
CBS एक banking व्यवस्था है, और Finacle उसका application।
e-KYC पहचान पक्की करता है, और AePS Aadhaar से चलने वाला payment system है।

## 27. याद रखने वाली बातें

अब पूरा topic, एक बार ऊपर से।
CBS, offices को एक system से जोड़ता है।
Finacle POSB का banking application है, और McCamish PLI और RPLI का।
SOL ID office को पहचानती है, और CIF ID customer को।
Teller Cash ID 12 अंकों की है: 8 अंकों की SOL ID, और 4 अंक।
Account SOL और Transaction SOL अलग हो सकते हैं; counter का हिसाब Transaction SOL पर।

HCCA CIF merger करता है, और HCRV 360-degree view देता है।
HFINRPT report बनाता है, HPR बनी report देता है।
EOD से पहले teller cash zero, और CSMDAY के बाद HO और SO में कोई लेनदेन नहीं।
Production उसी दिन की reports देता है, और MIS पिछले दिनों की।
CPC Circle का है, और CPRC Chennai में; digital और automatic लेनदेन का हिसाब CPRC में।

NEFT batches में चलता है, और RTGS हर लेनदेन अलग, real time में।
Sponsor bank IPPB है, और POSB का IFSC IPOS0000DOP।
Online outward NEFT free है; counter की ₹15,00,000 की सीमा, postal channel की है।

Re-KYC में CIF ID वही रहती है, और नाम और gender का मिलान 80% से ज़्यादा चाहिए।
POSA में Aadhaar निकासी, ₹20,000 तक बिना voucher।
Receipt और payment mismatch, अलग-अलग दर्ज होते हैं।
HIARM सिर्फ ब्याज बदलता है; Maker SBCO Supervisor, Checker Circle CPC Supervisor, और सीमा ₹5,00,000।

## 28. Close

Finacle की हर screen के पीछे, किसी depositor की मेहनत की कमाई है; अब आप उसका हर code सही नाम से पहचानते हैं।
