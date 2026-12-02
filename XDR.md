# XDR (Extended Detection and Response)

## 1. XDR Nedir?

**XDR (Extended Detection and Response)**, farklı güvenlik katmanlarından gelen verileri merkezi olarak bir araya getirerek tehditlerin tespit edilmesini, analiz edilmesini, ilişkilendirilmesini ve müdahale edilmesini sağlayan genişletilmiş bir siber güvenlik yaklaşımıdır.

Geleneksel güvenlik çözümleri genellikle belirli bir alana odaklanır. Örneğin EDR, endpoint cihazlarındaki aktiviteleri izlerken Network Security çözümleri ağ trafiğini, Email Security çözümleri ise e-posta tehditlerini takip eder.

XDR, bu farklı güvenlik katmanlarından gelen telemetri verilerini birleştirerek daha geniş bir güvenlik görünürlüğü oluşturmayı amaçlar.

Örneğin bir saldırgan:

1. Bir kullanıcıya zararlı bir e-posta gönderir.
2. Kullanıcı zararlı bağlantıya tıklar.
3. Endpoint üzerinde zararlı bir dosya çalıştırılır.
4. Saldırgan kullanıcı bilgilerini ele geçirmeye çalışır.
5. Ele geçirilen hesap üzerinden başka sistemlere erişir.
6. Şüpheli bir dış IP adresiyle iletişim kurar.

Bu olaylar farklı güvenlik araçlarında birbirinden bağımsız uyarılar oluşturabilir.

XDR, bu aktiviteleri farklı kaynaklardan gelen verilerle ilişkilendirerek tek bir saldırı zinciri olarak değerlendirmeye yardımcı olur.

XDR'nin temel amacı üç ana faaliyet üzerine kuruludur:

- **Extended Detection:** Birden fazla güvenlik katmanında tehditlerin tespit edilmesi.
- **Investigation:** Farklı kaynaklardan gelen olayların ilişkilendirilerek incelenmesi.
- **Response:** Tespit edilen tehditlere karşı merkezi ve koordineli müdahale gerçekleştirilmesi.

Kısacası XDR, yalnızca bir cihazda gerçekleşen şüpheli aktiviteyi değil, kurumun farklı güvenlik katmanlarına yayılan saldırı faaliyetlerini bir bütün olarak anlamaya çalışır.

---

## 2. XDR Hangi Güvenlik Katmanlarını Kapsar?

XDR'nin en önemli özelliklerinden biri farklı güvenlik kaynaklarından veri toplayabilmesidir.

Bu kaynaklar kullanılan ürüne ve platformun entegrasyon yeteneklerine göre değişebilir.

### 2.1. Endpoint Security

Bilgisayarlar, sunucular ve diğer uç noktalardaki aktiviteler takip edilir.

Toplanabilecek veriler:

- Process Creation
- Process Termination
- File Activities
- Registry Changes
- Network Connections
- User Activities
- Malware Detection

Endpoint verileri sayesinde sistemlerde gerçekleşen şüpheli işlemler analiz edilebilir.

### 2.2. Network Security

Ağ trafiği ve ağ üzerinde gerçekleşen iletişimler incelenir.

Örnek veriler:

- Source IP
- Destination IP
- Source Port
- Destination Port
- DNS Queries
- Network Connections
- Firewall Events
- IDS/IPS Alerts

Bu veriler sayesinde şüpheli dış bağlantılar, komuta kontrol (C2) iletişimleri ve olağan dışı ağ davranışları belirlenebilir.

### 2.3. Email Security

E-posta üzerinden gerçekleştirilen saldırıların tespit edilmesine yardımcı olur.

Örnek aktiviteler:

- Phishing Emails
- Malicious Attachments
- Suspicious Links
- Spoofed Email Addresses
- Business Email Compromise (BEC)
- Malicious URL Detection

E-posta verileri endpoint ve identity verileriyle ilişkilendirildiğinde saldırının sonraki aşamaları da araştırılabilir.

### 2.4. Cloud Security

Bulut ortamlarında gerçekleşen aktiviteler takip edilir.

Örnek veriler:

- Cloud Login Events
- API Activities
- Resource Changes
- Suspicious Cloud Access
- Unusual Data Transfers
- Configuration Changes

AWS, Microsoft Azure ve Google Cloud gibi platformlardan gelen güvenlik verileri XDR çözümlerine entegre edilebilir.

### 2.5. Identity Security

Kullanıcı hesapları ve kimlik doğrulama aktiviteleri analiz edilir.

Örnek aktiviteler:

- Failed Login Attempts
- Successful Logins
- Privilege Escalation
- Unusual Login Locations
- Suspicious Account Activities
- Multi-Factor Authentication Events

Identity verileri, saldırganların ele geçirilmiş hesapları kullanarak gerçekleştirdiği aktivitelerin belirlenmesinde önemlidir.

---

## 3. XDR Nasıl Çalışır?

XDR çözümleri farklı güvenlik kaynaklarından gelen telemetri verilerini toplar, analiz eder, ilişkilendirir ve tehditlere karşı müdahale süreçlerini destekler.

### 3.1. Data Collection (Veri Toplama)

XDR, entegre edilmiş güvenlik araçlarından telemetri verileri toplar.

Örnek veri kaynakları:

| Kaynak | Toplanan Veriler |
|---|---|
| Endpoint | Process, File, Registry, Network Events |
| Firewall | Network Traffic, Allowed/Blocked Connections |
| Email Security | Phishing, Malicious Attachments |
| Identity | Login, Authentication, Privilege Changes |
| Cloud | API Calls, Resource Changes, Access Events |
| Network Detection | DNS, Traffic Patterns, IDS/IPS Alerts |

Veriler agent, API, connector veya diğer entegrasyon yöntemleriyle platforma aktarılabilir.

### 3.2. Data Normalization (Veri Normalizasyonu)

Farklı güvenlik araçları kendi veri formatlarını kullanabilir.

XDR, bu verileri ortak bir veri modeline dönüştürerek farklı kaynaklardan gelen olayların birlikte analiz edilmesini kolaylaştırabilir.

Örneğin:

Bir Firewall şu bilgileri sağlayabilir:

- Source IP
- Destination IP
- Destination Port

Bir EDR çözümü ise şu bilgileri sağlayabilir:

- Process Name
- Process ID
- User
- Destination IP

Bu veriler ortak alanlar üzerinden ilişkilendirildiğinde aynı IP adresine yönelik aktiviteler daha kolay araştırılabilir.

### 3.3. Correlation (Olay İlişkilendirme)

XDR'nin en önemli yeteneklerinden biri farklı güvenlik kaynaklarından gelen olayları ilişkilendirmektir.

Örneğin:

- E-posta güvenliği zararlı bir bağlantı tespit eder.
- Endpoint çözümü aynı kullanıcı cihazında şüpheli bir process belirler.
- Identity sistemi olağan dışı bir oturum açma aktivitesi kaydeder.
- Firewall şüpheli bir dış bağlantı tespit eder.

XDR bu olayları zaman, kullanıcı, cihaz, IP adresi ve diğer ortak göstergeler üzerinden ilişkilendirebilir.

Böylece birbirinden bağımsız görünen olayların aynı saldırıyla bağlantılı olup olmadığı araştırılabilir.

### 3.4. Threat Detection (Tehdit Tespiti)

İlişkilendirilmiş veriler çeşitli tespit mekanizmalarıyla analiz edilir.

Kullanılabilecek yöntemler:

- Rule-Based Detection
- Behavioral Analysis
- Anomaly Detection
- Machine Learning
- Threat Intelligence
- Indicator-Based Detection
- Cross-Domain Correlation

Bu yöntemler bilinen tehditlerin yanı sıra farklı sistemlerde gerçekleşen şüpheli davranışların tespit edilmesine yardımcı olur.

### 3.5. Investigation (İnceleme)

Tespit edilen olaylar merkezi bir platform üzerinden incelenebilir.

Analistler:

- Etkilenen kullanıcıları belirler.
- Etkilenen cihazları inceler.
- Şüpheli IP adreslerini araştırır.
- Process Tree analiz eder.
- E-posta ve dosya aktivitelerini kontrol eder.
- Olayların zaman çizelgesini oluşturur.
- Saldırının kapsamını belirler.

### 3.6. Response (Müdahale)

XDR çözümleri entegre sistemler üzerinden koordineli müdahale gerçekleştirebilir.

Örnek müdahaleler:

- Endpoint cihazını ağdan izole etmek.
- Zararlı süreci sonlandırmak.
- Şüpheli dosyayı karantinaya almak.
- Zararlı URL veya IP adresini engellemek.
- Phishing e-postasını kullanıcıların posta kutularından kaldırmak.
- Ele geçirilmiş kullanıcı hesabını devre dışı bırakmak.
- Oturumları sonlandırmak.
- Belirli güvenlik aksiyonlarını otomatikleştirmek.

Müdahale yetenekleri ürünün entegrasyonlarına, yapılandırmasına ve verilen yetkilere bağlıdır.

---

## 4. XDR Mimarisi

Tipik bir XDR mimarisi birden fazla güvenlik kaynağının merkezi bir analiz ve müdahale platformuyla entegre edilmesi üzerine kuruludur.

### 4.1. Data Sources

XDR platformuna veri sağlayan güvenlik sistemleridir.

Örnekler:

- EDR
- Firewall
- Email Security
- Identity Provider
- Cloud Security
- Network Security

### 4.2. Data Collection Layer

Farklı kaynaklardan gelen telemetri verilerini toplar.

Bu süreç agent, API, connector ve diğer entegrasyon yöntemleriyle gerçekleştirilebilir.

### 4.3. Data Processing and Normalization

Toplanan verilerin işlenmesini, ortak formata dönüştürülmesini ve analiz için hazırlanmasını sağlar.

### 4.4. Analytics and Correlation Engine

Farklı kaynaklardan gelen olayları ilişkilendirir.

Şüpheli davranışları belirlemek için korelasyon kuralları, davranış analizi ve diğer tespit mekanizmalarını kullanabilir.

### 4.5. Investigation Console

Güvenlik analistlerinin olayları merkezi olarak görüntüleyip araştırdığı arayüzdür.

### 4.6. Response Engine

Tespit edilen tehditlere karşı müdahale işlemlerini gerçekleştirir veya ilgili güvenlik araçlarına müdahale komutları gönderir.

### Genel XDR Akışı

```text
       SECURITY DATA SOURCES

   +---------+  +---------+  +---------+
   |   EDR   |  | Firewall|  |  Email  |
   +---------+  +---------+  +---------+
        |           |            |
        +-----------+------------+
                    |
              +-----------+
              |   Cloud   |
              | Identity  |
              +-----------+
                    |
                    v
          DATA COLLECTION LAYER
                    |
                    v
          DATA NORMALIZATION
                    |
                    v
          ANALYTICS & CORRELATION
                    |
                    v
             THREAT DETECTION
                    |
                    v
             INVESTIGATION
                    |
                    v
             RESPONSE ENGINE
                    |
                    v
          COORDINATED RESPONSE
```

Not: Bu şema genel bir XDR mimarisini temsil eder. Ürünlere göre veri işleme, depolama, analiz ve müdahale mimarileri farklılık gösterebilir.

---

## 5. EDR ve XDR Arasındaki Fark

EDR ve XDR birbirleriyle ilişkili teknolojilerdir ancak odaklandıkları güvenlik alanları farklıdır.

EDR, endpoint cihazlarında gerçekleşen aktiviteleri izlemeye ve bu cihazlardaki tehditlere müdahale etmeye odaklanır.

XDR ise endpoint verilerinin yanı sıra network, email, cloud ve identity gibi farklı güvenlik kaynaklarını da bir araya getirir.

| Özellik | EDR | XDR |
|---|---|---|
| Temel Odak | Endpoint Security | Birden fazla güvenlik katmanı |
| Veri Kaynakları | Endpoint | Endpoint, Network, Email, Cloud, Identity |
| Process Monitoring | Evet | Entegrasyon üzerinden |
| Network Visibility | Endpoint bağlantıları | Daha geniş ağ verileri |
| Email Security | Temel kapsamı değildir | Entegrasyonla desteklenebilir |
| Cloud Security | Ürüne göre değişir | Entegrasyonla desteklenebilir |
| Event Correlation | Endpoint odaklı | Cross-Domain Correlation |
| Investigation | Endpoint olayları | Birden fazla güvenlik katmanında |
| Response | Endpoint müdahalesi | Koordineli müdahale |

**Önemli:** XDR, EDR'nin tamamen yerine geçen bir teknoloji olarak değerlendirilmemelidir. EDR, birçok XDR mimarisinin önemli veri kaynaklarından biridir.

---

## 6. XDR, SIEM ve SOAR Arasındaki Farklar

Bu üç teknoloji güvenlik operasyonlarında sıkça birlikte anılır. Ancak farklı amaçlara ve yeteneklere sahiptir.

### 6.1. SIEM (Security Information and Event Management)

SIEM, farklı sistemlerden gelen logları merkezi olarak toplar, saklar, analiz eder ve korelasyon gerçekleştirir.

Temel özellikleri:

- Merkezi log yönetimi.
- Log korelasyonu.
- Detection Rules.
- Security Alert Generation.
- Dashboard ve Reporting.
- Threat Hunting desteği.

Örnek: Bir SIEM çözümü Windows Event Logs, Firewall Logs ve EDR Alerts verilerini aynı platformda analiz edebilir.

### 6.2. SOAR (Security Orchestration, Automation and Response)

SOAR, güvenlik operasyonlarındaki tekrarlayan görevleri otomatikleştirmeye ve farklı güvenlik araçları arasında iş akışları oluşturmaya odaklanır.

Örnek işlemler:

- Alert geldiğinde otomatik IP reputation kontrolü.
- Şüpheli dosyanın hash değerini analiz etme.
- Güvenlik ekibine bildirim gönderme.
- Onay sonrasında kullanıcı hesabını devre dışı bırakma.
- Olay kaydı oluşturma.

### 6.3. XDR (Extended Detection and Response)

XDR, farklı güvenlik kaynaklarından gelen verileri birleştirerek tehdit tespiti, korelasyon, inceleme ve müdahale süreçlerini genişletir.

### Karşılaştırma

| Teknoloji | Temel Amaç |
|---|---|
| SIEM | Log toplama, korelasyon ve güvenlik analizi |
| SOAR | Güvenlik süreçlerini otomatikleştirme |
| EDR | Endpoint tehdit tespiti ve müdahalesi |
| XDR | Farklı güvenlik katmanlarında genişletilmiş tespit ve müdahale |

### XDR ve SIEM Birlikte Kullanılabilir mi?

Evet.

XDR ve SIEM birbirini tamamlayabilir.

Örneğin:

1. XDR, endpoint ve identity aktivitelerini ilişkilendirerek bir tehdit tespit eder.
2. XDR tarafından oluşturulan alarm SIEM platformuna aktarılır.
3. SIEM, firewall ve diğer sistemlerin loglarını inceleyerek olayın kapsamını genişletir.
4. SOC analisti olayları değerlendirir.
5. SOAR üzerinden müdahale iş akışı başlatılabilir.

Bu mimari, kurumun güvenlik operasyonlarının daha bütünsel şekilde yürütülmesine yardımcı olur.

---

## 7. XDR'nin Tespit Edebileceği Saldırı Senaryoları

XDR'nin güçlü yönlerinden biri farklı sistemlerdeki aktiviteleri bir araya getirerek saldırı zincirini görünür hale getirmesidir.

### 7.1. Phishing Attack

Senaryo:

1. Kullanıcıya zararlı bir e-posta gönderilir.
2. Kullanıcı e-postadaki bağlantıya tıklar.
3. Zararlı dosya endpoint cihazına indirilir.
4. EDR, dosyanın çalıştırıldığını tespit eder.
5. Network Security, şüpheli dış bağlantıyı belirler.

XDR bu olayları ilişkilendirerek phishing saldırısının sonraki aşamalarını araştırmaya yardımcı olur.

### 7.2. Credential Theft

Senaryo:

1. Endpoint üzerinde LSASS sürecine şüpheli erişim gerçekleşir.
2. EDR bu davranışı tespit eder.
3. Identity sistemi olağan dışı kimlik doğrulama aktiviteleri kaydeder.
4. Aynı kullanıcı hesabıyla başka bir cihazdan erişim gerçekleştirilir.
5. Network Security şüpheli bağlantılar belirler.

XDR bu aktiviteleri ilişkilendirerek kimlik bilgilerinin ele geçirilmiş olabileceğini ortaya çıkarabilir.

### 7.3. Lateral Movement

Senaryo:

1. Saldırgan bir endpoint cihazını ele geçirir.
2. Kullanıcı kimlik bilgilerini elde etmeye çalışır.
3. SMB veya Remote PowerShell üzerinden başka bir sisteme erişir.
4. Yeni cihazda şüpheli process aktiviteleri gerçekleşir.
5. Firewall ve endpoint verileri şüpheli bağlantıları gösterir.

XDR, birden fazla endpoint ve ağ verisini ilişkilendirerek yatay hareket faaliyetlerinin araştırılmasını kolaylaştırır.

### 7.4. Data Exfiltration

Senaryo:

1. Saldırgan kurum içindeki hassas dosyalara erişir.
2. Dosyalar sıkıştırılır.
3. Endpoint üzerinden dış bağlantı kurulur.
4. Ağ trafiğinde olağan dışı veri aktarımı gözlemlenir.
5. Cloud veya identity loglarında şüpheli erişim aktiviteleri belirlenir.

XDR, endpoint ve network verilerini ilişkilendirerek olası veri sızıntısı faaliyetlerinin tespit edilmesine yardımcı olabilir.

---

## 8. MITRE ATT&CK ve XDR İlişkisi

MITRE ATT&CK, saldırganların kullandığı taktik ve teknikleri sınıflandıran bir bilgi tabanıdır.

XDR çözümleri, farklı güvenlik katmanlarından gelen olayları MITRE ATT&CK teknikleriyle ilişkilendirebilir.

Örnek teknikler:

| Technique ID | Technique | Açıklama |
|---|---|---|
| T1566 | Phishing | Kimlik avı saldırıları |
| T1059.001 | PowerShell | PowerShell üzerinden komut çalıştırılması |
| T1003 | OS Credential Dumping | İşletim sisteminden kimlik bilgisi elde edilmesi |
| T1021.002 | SMB/Windows Admin Shares | SMB üzerinden uzak sistemlere erişim |
| T1071 | Application Layer Protocol | Uygulama katmanı protokolleri üzerinden iletişim |
| T1041 | Exfiltration Over C2 Channel | C2 kanalı üzerinden veri sızdırılması |
| T1078 | Valid Accounts | Geçerli hesapların kötüye kullanılması |

MITRE ATT&CK, analistlerin saldırı davranışlarını standart bir çerçevede sınıflandırmasına ve tespit kapsamını değerlendirmesine yardımcı olur.

Bir XDR alarmının ATT&CK tekniğiyle eşleştirilmesi, ilgili saldırının kesin olarak gerçekleştiğini tek başına kanıtlamaz.

---

## 9. SOC Analyst İçin XDR Kullanımı

XDR, SOC analistlerinin farklı güvenlik araçlarından gelen verileri tek bir inceleme sürecinde değerlendirmesine yardımcı olur.

### Örnek SOC Investigation Senaryosu

**Senaryo:** Bir kullanıcıya phishing e-postası gönderilmiş ve kullanıcı zararlı bağlantıya tıklamış.

Analistin izleyeceği süreç:

### 1. Alert Analysis

- Alarmın önem seviyesi incelenir.
- Etkilenen kullanıcı belirlenir.
- İlgili endpoint cihazı kontrol edilir.
- Alarmın hangi güvenlik kaynağından geldiği belirlenir.

### 2. Email Investigation

- Gönderen adresi incelenir.
- E-posta başlıkları analiz edilir.
- Zararlı URL kontrol edilir.
- E-posta ekleri araştırılır.
- Aynı e-postanın başka kullanıcılara gönderilip gönderilmediği kontrol edilir.

### 3. Endpoint Investigation

- İlgili cihazdaki process aktiviteleri incelenir.
- Şüpheli dosyaların hash değerleri alınır.
- Parent-Child Process ilişkileri kontrol edilir.
- Zararlı dosyanın çalıştırılıp çalıştırılmadığı araştırılır.

### 4. Identity Investigation

- Kullanıcının oturum açma aktiviteleri incelenir.
- Olağan dışı girişler araştırılır.
- MFA aktiviteleri kontrol edilir.
- Şüpheli oturumlar belirlenir.

### 5. Network Investigation

- Şüpheli IP adresleri incelenir.
- DNS sorguları kontrol edilir.
- Dış bağlantılar araştırılır.
- Olası C2 iletişimi değerlendirilir.

### 6. Incident Assessment

- Saldırının başarılı olup olmadığı değerlendirilir.
- Etkilenen kullanıcı ve cihazlar belirlenir.
- Olayın kapsamı ortaya çıkarılır.
- İlişkili güvenlik uyarıları birleştirilir.

### 7. Response

Tehdit doğrulanırsa:

- Endpoint izole edilir.
- Zararlı dosya karantinaya alınır.
- Phishing e-postası diğer kullanıcılardan kaldırılır.
- Kullanıcı hesabı için gerekli güvenlik önlemleri uygulanır.
- Şüpheli IP ve URL değerleri engellenir.
- Olay raporlanır.

Bu senaryoda XDR'nin temel avantajı, farklı güvenlik katmanlarında gerçekleşen aktivitelerin tek bir olay kapsamında değerlendirilebilmesidir.

---

## 10. XDR Alanında Kullanılan Önemli Araçlar

XDR alanında farklı üreticilerin sunduğu platformlar bulunmaktadır.

| Araç | Açıklama |
|---|---|
| Microsoft Defender XDR | Microsoft güvenlik ürünlerinden gelen sinyalleri birleştiren XDR platformu |
| Cortex XDR | Palo Alto Networks tarafından sunulan tespit ve müdahale platformu |
| CrowdStrike Falcon | Endpoint merkezli güvenlik platformu ve genişletilmiş güvenlik yetenekleri |
| SentinelOne Singularity | Endpoint ve diğer güvenlik kaynaklarında tespit ve müdahale yetenekleri sunan platform |
| Trend Vision One | Trend Micro'nun genişletilmiş güvenlik ve tehdit yönetimi platformu |
| Sophos XDR | Farklı güvenlik kaynaklarından gelen verileri birleştiren tespit ve müdahale çözümü |
| Trellix XDR | Farklı güvenlik katmanlarında tehdit tespiti ve müdahalesini destekleyen platform |

**Not:** Bu ürünlerin kapsamları, entegrasyonları ve lisanslara bağlı özellikleri birbirinden farklıdır. Bir ürünün XDR olarak sunulması, tüm güvenlik kaynaklarını varsayılan olarak desteklediği anlamına gelmez.

---

## 11. XDR'nin Avantajları

- Farklı güvenlik katmanlarında görünürlük sağlar.
- Birbirinden bağımsız güvenlik uyarılarını ilişkilendirebilir.
- Saldırı zincirinin daha iyi anlaşılmasına yardımcı olur.
- Tehdit araştırma süreçlerini kolaylaştırır.
- Merkezi güvenlik yönetimini destekler.
- Olaylara müdahale süresini azaltabilir.
- Güvenlik araçları arasındaki entegrasyonu artırır.
- Threat Hunting faaliyetlerini destekler.
- Güvenlik operasyonlarında analistlerin karar verme sürecini kolaylaştırır.
- Otomatik ve koordineli müdahale imkânları sunabilir.

---

## 12. XDR'nin Sınırlamaları

XDR güçlü bir güvenlik yaklaşımı olsa da bazı sınırlamaları bulunmaktadır.

### 12.1. Integration Dependency

XDR'nin görünürlüğü, entegre edilen güvenlik kaynaklarına ve bu kaynakların sağladığı verilere bağlıdır.

Bir güvenlik kaynağının entegre edilmemesi veya yeterli telemetri sağlamaması görünürlük kaybına neden olabilir.

### 12.2. Vendor Lock-in

Bazı XDR çözümleri belirli üreticilerin güvenlik ekosistemleriyle daha güçlü entegrasyon sunabilir.

Bu durum farklı üreticilerin ürünlerini kullanan kurumlarda entegrasyon ve yönetim zorlukları oluşturabilir.

### 12.3. Alert Overload

Farklı güvenlik kaynaklarından gelen çok sayıda alarm analistlerin iş yükünü artırabilir.

### 12.4. Data Quality

Eksik, hatalı veya tutarsız telemetri verileri olay korelasyonunun kalitesini düşürebilir.

### 12.5. Cost and Complexity

XDR platformlarının kurulumu, lisanslanması, entegrasyonu ve yönetimi maliyetli olabilir.

### 12.6. False Positives

XDR sistemleri de yanlış pozitif alarmlar üretebilir. Bu nedenle analist incelemesi ve detection tuning önemlidir.

---

## 13. XDR, NDR ve MDR Kavramları

XDR ile birlikte karşılaşılabilecek diğer önemli kavramlar NDR ve MDR'dir.

### 13.1. NDR (Network Detection and Response)

NDR, ağ trafiğini analiz ederek ağ üzerinde gerçekleşen şüpheli aktiviteleri tespit etmeye ve müdahale etmeye odaklanır.

Örnek tespitler:

- Suspicious Network Traffic
- Command and Control Communication
- Lateral Movement
- Unusual Data Transfer
- Network Anomalies

EDR endpoint aktivitelerini izlerken NDR ağ üzerindeki davranışlara odaklanır.

### 13.2. MDR (Managed Detection and Response)

MDR, kurumlara dışarıdan uzman ekipler tarafından sunulan yönetilen tehdit tespiti ve müdahale hizmetidir.

MDR hizmetlerinde:

- Güvenlik izleme
- Alert Triage
- Threat Hunting
- Incident Investigation
- Incident Response

gibi faaliyetler yürütülebilir.

**Önemli:** XDR bir teknoloji ve platform yaklaşımıdır. MDR ise bir hizmet modelidir. Bir MDR sağlayıcısı operasyonlarında XDR, EDR ve SIEM gibi teknolojilerden yararlanabilir.

---

## 14. EDR, XDR, NDR, SIEM, SOAR ve MDR Karşılaştırması

| Teknoloji | Odak Noktası |
|---|---|
| EDR | Endpoint tehdit tespiti ve müdahalesi |
| XDR | Birden fazla güvenlik katmanında tespit ve müdahale |
| NDR | Network tehdit tespiti ve müdahalesi |
| SIEM | Merkezi log yönetimi ve korelasyon |
| SOAR | Güvenlik süreçlerinin otomasyonu |
| MDR | Yönetilen güvenlik izleme ve müdahale hizmeti |

Bu teknolojiler birbirinin doğrudan alternatifi değildir. Kurumların güvenlik ihtiyaçlarına göre birlikte kullanılabilirler.

---

## 15. XDR Alanında Öğrenilmesi Gereken Konular

XDR teknolojisini anlayabilmek ve SOC operasyonlarında kullanabilmek için farklı güvenlik alanlarında temel bilgi sahibi olmak önemlidir.

### Endpoint Security

- Windows Internals
- Process Analysis
- Sysmon
- EDR Telemetry
- Malware Analysis
- Endpoint Investigation

### Network Security

- TCP/IP
- DNS
- HTTP/HTTPS
- Firewall Logs
- IDS/IPS
- Network Traffic Analysis
- Wireshark

### Identity Security

- Active Directory
- Authentication
- Kerberos
- NTLM
- Privilege Escalation
- Identity Monitoring

### Cloud Security

- AWS Security
- Microsoft Azure
- Microsoft Entra ID
- Cloud Logging
- Cloud Identity
- API Security

### Detection Engineering

- MITRE ATT&CK
- Sigma Rules
- YARA
- Behavioral Detection
- Event Correlation
- Threat Hunting
- Detection Logic

### Incident Response

- Alert Triage
- Incident Investigation
- IOC Analysis
- Root Cause Analysis
- Containment
- Eradication
- Recovery

---

## 16. Sonuç

XDR, modern siber güvenlik operasyonlarında farklı güvenlik katmanlarını bir araya getirerek daha geniş bir tehdit görünürlüğü sağlamayı amaçlayan önemli bir teknolojidir.

EDR gibi yalnızca endpoint cihazlarına odaklanmak yerine network, email, cloud ve identity gibi farklı kaynaklardan gelen verileri ilişkilendirerek saldırıların daha kapsamlı şekilde incelenmesini sağlar.

Özellikle SOC Analyst, Blue Team ve Detection Engineering alanlarında ilerlemek isteyen kişiler için XDR'nin çalışma mantığını anlamak önemlidir.

XDR teknolojisini etkili kullanabilmek için yalnızca platformun arayüzünü öğrenmek yeterli değildir. Endpoint Security, Network Security, Identity Security, Cloud Security, Log Analysis ve Incident Response konularının birlikte değerlendirilmesi gerekir.

**Unutulmamalıdır ki modern saldırılar tek bir güvenlik katmanında gerçekleşmez. Bu nedenle tehditleri anlamak için farklı sistemlerden gelen güvenlik sinyallerini bir bütün olarak değerlendirmek gerekir.**

---

## 17. References (Kaynaklar)

- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Security – Extended Detection and Response](https://www.microsoft.com/en-us/security/business/security-101/what-is-xdr)
- [Palo Alto Networks – What is XDR?](https://www.paloaltonetworks.com/cyberpedia/what-is-xdr)
- [CrowdStrike – What is XDR?](https://www.crowdstrike.com/en-us/cybersecurity-101/endpoint-security/extended-detection-and-response-xdr/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [Microsoft Security Documentation](https://learn.microsoft.com/en-us/security/)
- [Sophos XDR](https://www.sophos.com/en-us/products/extended-detection-and-response)

---

**Tags:** `#CyberSecurity` `#XDR` `#ExtendedDetectionAndResponse` `#BlueTeam` `#SOC` `#EDR` `#SIEM` `#SOAR` `#DetectionEngineering` `#MITREATTACK`
