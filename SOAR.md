# SOAR (Security Orchestration, Automation and Response)

## 1. SOAR Nedir?

**SOAR (Security Orchestration, Automation and Response)**, güvenlik operasyonlarında kullanılan farklı araçların entegre edilmesini, tekrarlayan güvenlik görevlerinin otomatikleştirilmesini ve güvenlik olaylarına müdahale süreçlerinin yönetilmesini sağlayan bir siber güvenlik teknolojisidir.

Modern SOC (Security Operations Center) ortamlarında analistler gün içerisinde çok sayıda güvenlik alarmıyla karşılaşır. Bu alarmların incelenmesi, IP adreslerinin araştırılması, dosya hash değerlerinin kontrol edilmesi, kullanıcı hesaplarının doğrulanması ve olayların raporlanması zaman alabilir.

Bu işlemlerin büyük bir kısmı belirli kurallar ve iş akışları kullanılarak otomatikleştirilebilir.

SOAR, farklı güvenlik araçlarını bir araya getirerek bu süreçlerin daha hızlı, tutarlı ve verimli yürütülmesini amaçlar.

SOAR üç temel kavram üzerine kuruludur:

- **Security Orchestration:** Farklı güvenlik araçlarının ve sistemlerinin birbirleriyle entegre edilmesi ve koordineli çalıştırılması.
- **Automation:** Tekrarlayan güvenlik görevlerinin otomatik olarak gerçekleştirilmesi.
- **Response:** Güvenlik olaylarına karşı belirlenen prosedürler doğrultusunda müdahale edilmesi.

Kısacası SOAR, güvenlik analistlerinin manuel olarak gerçekleştirdiği tekrarlayan işlemleri otomatikleştirerek olay müdahale süreçlerini kolaylaştırır.

---

## 2. SOAR Neden Gereklidir?

Bir SOC ortamında farklı güvenlik araçları sürekli olarak alarm üretir.

Örneğin:

- SIEM sisteminde şüpheli bir IP adresi tespit edilir.
- EDR çözümü zararlı bir process algılar.
- Firewall şüpheli bir bağlantıyı engeller.
- Email Security sistemi phishing e-postası tespit eder.
- Identity sistemi olağan dışı kullanıcı girişlerini kaydeder.

Bu olayların her biri analist tarafından ayrı ayrı incelenebilir.

Analistin gerçekleştirmesi gereken işlemler:

1. Alarmı incelemek.
2. İlgili IP adresini araştırmak.
3. Dosya hash değerini kontrol etmek.
4. Threat Intelligence kaynaklarından bilgi toplamak.
5. Kullanıcı ve cihaz bilgilerini doğrulamak.
6. Olayın önem seviyesini belirlemek.
7. Gerekirse müdahale gerçekleştirmek.
8. Olayı dokümante etmek.

Bu işlemler çok sayıda alarm için tekrarlandığında ciddi bir operasyonel yük oluşturur.

SOAR, bu görevleri otomatik iş akışlarına dönüştürerek analistlerin daha karmaşık güvenlik olaylarına odaklanmasını sağlar.

---

## 3. SOAR'ın Temel Bileşenleri

SOAR platformları genel olarak üç temel yetenek üzerine kuruludur.

### 3.1. Security Orchestration

Orchestration, farklı güvenlik araçlarının birbirleriyle entegre edilmesini ve koordineli şekilde çalışmasını ifade eder.

Bir SOC ortamında farklı üreticilere ait birçok güvenlik aracı bulunabilir.

Örnek sistemler:

- SIEM
- EDR
- Firewall
- Threat Intelligence Platforms
- Email Security
- Ticketing Systems
- Identity Management

SOAR, bu sistemlerle API veya hazır entegrasyonlar üzerinden iletişim kurabilir.

Örneğin:

1. SIEM bir güvenlik alarmı üretir.
2. SOAR alarmı alır.
3. Threat Intelligence servisine IP adresini sorgulatır.
4. EDR platformundan ilgili cihaz bilgilerini alır.
5. Sonuçları analiz iş akışına aktarır.
6. Gerekirse Firewall üzerinden engelleme işlemi başlatır.

Bu sayede farklı güvenlik araçları tek bir iş akışı içerisinde çalışabilir.

### 3.2. Security Automation

Automation, güvenlik operasyonlarında tekrarlanan görevlerin insan müdahalesi olmadan gerçekleştirilmesidir.

Otomatikleştirilebilecek işlemler:

- IP Reputation Check
- File Hash Analysis
- Domain Reputation Check
- URL Analysis
- Threat Intelligence Lookup
- Alert Enrichment
- User Notification
- Ticket Creation
- Security Reporting

Örneğin SIEM üzerinden şüpheli bir IP adresi alarmı geldiğinde SOAR otomatik olarak bu IP adresini bir Threat Intelligence servisine sorgulatabilir.

Sonuçları alarak alarmın zenginleştirilmesini sağlayabilir.

### 3.3. Security Response

Response, güvenlik olaylarına karşı gerçekleştirilen müdahale işlemleridir.

SOAR üzerinden otomatik veya onay mekanizmasıyla gerçekleştirilebilecek işlemler:

- IP adresini Firewall üzerinden engellemek.
- Zararlı dosyayı karantinaya almak.
- Endpoint cihazını izole etmek.
- Kullanıcı hesabını geçici olarak devre dışı bırakmak.
- Şüpheli oturumları sonlandırmak.
- Phishing e-postasını posta kutularından kaldırmak.
- Güvenlik ekibine bildirim göndermek.

Her müdahalenin otomatik gerçekleştirilmesi doğru değildir. Özellikle kritik sistemleri etkileyebilecek işlemlerde analist onayı gerekebilir.

---

## 4. SOAR Nasıl Çalışır?

SOAR platformları belirli tetikleyiciler ve koşullar üzerinden çalışan otomatik iş akışları kullanır.

Bu iş akışları genellikle **Playbook** olarak adlandırılır.

Genel çalışma süreci aşağıdaki aşamalardan oluşur.

### 4.1. Trigger (Tetikleyici)

Otomasyonun başlamasını sağlayan olaydır.

Örnekler:

- SIEM alarmı oluşması.
- EDR üzerinden malware tespiti.
- Phishing e-postası bildirimi.
- Şüpheli IP adresi tespit edilmesi.
- Kullanıcı tarafından olay bildirimi yapılması.

### 4.2. Data Collection (Veri Toplama)

SOAR, tetikleyici olayla ilgili ek verileri toplar.

Örnek:

- Source IP
- Destination IP
- Username
- Hostname
- File Hash
- Domain
- URL
- Alert Severity

### 4.3. Enrichment (Veri Zenginleştirme)

Toplanan veriler dış kaynaklar veya entegre güvenlik araçları üzerinden araştırılır.

Örneğin bir IP adresi için:

- VirusTotal sorgusu
- AbuseIPDB sorgusu
- IP Reputation kontrolü
- Geolocation bilgisi
- Threat Intelligence kontrolü

Bu işlem sayesinde alarmın arkasındaki aktivite hakkında daha fazla bilgi elde edilir.

### 4.4. Decision Making (Karar Verme)

Toplanan bilgiler belirlenen koşullara göre değerlendirilir.

Örneğin:

- IP adresi zararlı olarak işaretlenmiş mi?
- Alarmın önem seviyesi yüksek mi?
- İlgili kullanıcı kritik yetkilere sahip mi?
- Aktivite bilinen bir tehdit göstergesiyle eşleşiyor mu?

Belirlenen koşullara göre iş akışının sonraki adımı seçilir.

### 4.5. Response (Müdahale)

Gerekli koşullar sağlandığında müdahale işlemleri gerçekleştirilir.

Örneğin:

- IP adresi engellenir.
- Endpoint izole edilir.
- Güvenlik ekibine bildirim gönderilir.
- Olay kaydı oluşturulur.

### 4.6. Reporting (Raporlama)

Gerçekleştirilen işlemler kayıt altına alınır.

Raporlarda şu bilgiler bulunabilir:

- Olayın kaynağı.
- Tetiklenen playbook.
- Toplanan veriler.
- Gerçekleştirilen analizler.
- Alınan aksiyonlar.
- İşlemin sonucu.
- Analist onayı ve müdahale zamanı.

---

## 5. SOAR Mimarisi

Tipik bir SOAR mimarisi farklı güvenlik araçlarıyla entegre çalışan merkezi bir otomasyon platformundan oluşur.

### 5.1. Data Sources

SOAR platformuna olay ve alarm sağlayan sistemlerdir.

Örnekler:

- SIEM
- EDR
- Firewall
- Email Security
- IDS/IPS
- Threat Intelligence

### 5.2. Integration Layer

Farklı güvenlik araçlarıyla iletişim kurulmasını sağlar.

Bu entegrasyonlar genellikle:

- REST API
- Webhooks
- Connectors
- Built-in Integrations

üzerinden gerçekleştirilir.

### 5.3. Playbook Engine

Otomatik iş akışlarının oluşturulduğu ve çalıştırıldığı bileşendir.

Belirli koşullara göre farklı işlemler gerçekleştirir.

### 5.4. Automation Engine

Playbook içerisindeki görevleri yürütür.

Örneğin IP sorgulama, dosya analizi, bildirim gönderme ve güvenlik araçlarına komut iletme işlemleri bu bileşen üzerinden gerçekleştirilebilir.

### 5.5. Case Management

Güvenlik olaylarının takip edilmesini sağlar.

Analistler:

- Olayları görüntüleyebilir.
- Olaylara öncelik verebilir.
- Görev atayabilir.
- Olay geçmişini inceleyebilir.
- Müdahale sonuçlarını kaydedebilir.

### 5.6. Reporting and Dashboard

Otomasyon süreçlerinin performansını ve sonuçlarını gösterir.

Örnek metrikler:

- Otomatik işlenen alarm sayısı.
- Ortalama müdahale süresi.
- Başarılı playbook sayısı.
- Analist onayı bekleyen olaylar.
- Otomasyon hata oranı.

### Genel SOAR Akışı

```text
          SECURITY TOOLS
                 |
       +---------+---------+
       |         |         |
      SIEM      EDR     FIREWALL
       |         |         |
       +---------+---------+
                 |
                 v
          SOAR PLATFORM
                 |
          DATA COLLECTION
                 |
                 v
          DATA ENRICHMENT
                 |
                 v
           PLAYBOOK ENGINE
                 |
                 v
          DECISION MAKING
                 |
          +------+------+
          |             |
       Condition      Condition
          A              B
          |              |
          v              v
       Response       Analyst Review
          |              |
          +------+-------+
                 |
                 v
          REPORTING & CASE
             MANAGEMENT
```

Not: Bu şema genel bir SOAR mimarisini temsil eder. Ürünlere göre bileşenler ve iş akışları farklılık gösterebilir.

---

## 6. Playbook Nedir?

**Playbook**, belirli bir güvenlik olayına karşı gerçekleştirilecek işlemleri ve karar adımlarını tanımlayan otomatik iş akışıdır.

SOAR teknolojisinin en önemli bileşenlerinden biridir.

Bir playbook, analistin belirli bir olay karşısında normalde manuel olarak gerçekleştirdiği işlemleri standartlaştırır.

Örneğin bir phishing alarmı için hazırlanan playbook şu adımları içerebilir:

1. Phishing alarmını al.
2. Gönderen e-posta adresini kontrol et.
3. E-posta içerisindeki URL'leri çıkar.
4. URL'leri Threat Intelligence servislerinde sorgula.
5. Dosya eklerinin hash değerlerini kontrol et.
6. Zararlı olduğu doğrulanırsa ilgili e-postayı karantinaya al.
7. Etkilenen kullanıcıları belirle.
8. Güvenlik ekibine bildirim gönder.
9. Olay kaydı oluştur.

### Playbook Örneği

**Senaryo:** Şüpheli IP adresi tespit edilmesi.

```text
START
  |
  v
Receive SIEM Alert
  |
  v
Extract Source IP
  |
  v
Query Threat Intelligence
  |
  v
Is IP Malicious?
  |
  +------ YES ------+
  |                 |
  v                 v
Block IP         Create Alert
  |                 |
  v                 |
Notify SOC           |
  |                 |
  +--------+--------+
           |
           v
       Create Case
           |
           v
          END
```

Bu örnek temel bir playbook mantığını gösterir. Gerçek ortamlarda engelleme işlemi öncesinde analist onayı veya ek doğrulama adımları kullanılabilir.

---

## 7. SOAR ve SIEM Arasındaki Fark

SIEM ve SOAR güvenlik operasyonlarında sıklıkla birlikte kullanılan iki teknolojidir.

Ancak temel amaçları farklıdır.

### 7.1. SIEM (Security Information and Event Management)

SIEM farklı sistemlerden log toplar, verileri analiz eder, korelasyon gerçekleştirir ve güvenlik alarmları oluşturur.

Temel görevleri:

- Log Collection
- Log Management
- Event Correlation
- Threat Detection
- Alert Generation
- Threat Hunting

### 7.2. SOAR (Security Orchestration, Automation and Response)

SOAR, güvenlik operasyonlarında farklı araçları entegre eder ve tekrarlayan görevleri otomatikleştirir.

Temel görevleri:

- Security Orchestration
- Workflow Automation
- Alert Enrichment
- Incident Response
- Playbook Execution
- Case Management

### Karşılaştırma

| Özellik | SIEM | SOAR |
|---|---|---|
| Log Collection | Temel yetenek | Entegrasyona bağlı |
| Log Analysis | Evet | Temel amacı değildir |
| Event Correlation | Evet | Playbook ve iş akışlarıyla |
| Alert Generation | Evet | Genellikle gelen alarmları işler |
| Automation | Sınırlı veya ürüne bağlı | Temel yetenek |
| Playbooks | Ürüne bağlı | Temel yetenek |
| Incident Response | Destekleyebilir | Temel odak |
| Case Management | Ürüne bağlı | Yaygın yetenek |

### SIEM ve SOAR Birlikte Nasıl Çalışır?

1. SIEM şüpheli bir IP adresi tespit eder.
2. SIEM alarmı SOAR platformuna gönderir.
3. SOAR IP adresini Threat Intelligence kaynaklarında sorgular.
4. Sonuçlara göre alarmı zenginleştirir.
5. Belirlenen koşullar sağlanırsa müdahale sürecini başlatır.
6. Olay kaydı oluşturur ve SOC ekibine bildirim gönderir.

**Önemli:** SIEM ve SOAR birbirinin alternatifi değildir. SIEM tehditlerin tespit edilmesine ve analiz edilmesine odaklanırken SOAR bu tespitlerin ardından yürütülen operasyonel süreçleri otomatikleştirmeye yardımcı olur.

---

## 8. SOAR, EDR ve XDR Arasındaki İlişki

Bu üç teknoloji farklı amaçlara hizmet eder ancak birlikte çalışabilir.

| Teknoloji | Temel Görev |
|---|---|
| EDR | Endpoint aktivitelerini izlemek, tehditleri tespit etmek ve müdahale etmek |
| XDR | Farklı güvenlik katmanlarından gelen verileri ilişkilendirmek ve tehditlere müdahale etmek |
| SOAR | Güvenlik araçlarını entegre etmek ve müdahale iş akışlarını otomatikleştirmek |

### Birlikte Kullanım Senaryosu

1. EDR bir endpoint üzerinde şüpheli process tespit eder.
2. XDR bu aktiviteyi network ve identity verileriyle ilişkilendirir.
3. XDR bir güvenlik alarmı oluşturur.
4. SOAR alarmı alır.
5. İlgili dosyanın hash değerini Threat Intelligence servisinde sorgular.
6. Tehdit doğrulanırsa ilgili cihazın izole edilmesi için EDR platformuna komut gönderir.
7. Olay kaydı oluşturur ve SOC ekibini bilgilendirir.

Bu yapı güvenlik tespitinden müdahaleye kadar olan sürecin daha koordineli yürütülmesini sağlar.

---

## 9. SOC Analyst İçin SOAR Kullanımı

SOAR, SOC ekiplerinin tekrarlayan görevleri daha hızlı gerçekleştirmesine yardımcı olur.

Bir SOC analisti SOAR kullanarak alarm zenginleştirme, IOC analizi, olay yönetimi ve müdahale süreçlerini otomatikleştirebilir.

### Örnek SOC Senaryosu: Phishing Attack

**Senaryo:** SIEM üzerinden şüpheli bir phishing e-postası alarmı oluşturuldu.

Analistin manuel olarak gerçekleştirebileceği işlemler:

- E-posta gönderenini incelemek.
- URL adreslerini çıkarmak.
- URL reputation kontrolü yapmak.
- Dosya eklerinin hash değerlerini araştırmak.
- Kullanıcı aktivitelerini kontrol etmek.
- Gerekirse e-postayı karantinaya almak.

SOAR bu işlemlerin önemli bir bölümünü otomatikleştirebilir.

### SOAR Playbook Süreci

**1. Alert Trigger**

SIEM üzerinden gelen phishing alarmı playbook'u tetikler.

**2. Data Extraction**

- Sender Email
- Recipient Email
- Subject
- URL
- Attachment Hash

bilgileri çıkarılır.

**3. Threat Intelligence Lookup**

URL ve hash değerleri ilgili Threat Intelligence servislerinde sorgulanır.

**4. Decision Making**

Elde edilen sonuçlar değerlendirilir.

Örneğin URL zararlı olarak doğrulanmışsa müdahale süreci başlatılır.

**5. Response**

- Zararlı e-posta karantinaya alınır.
- Aynı e-postanın gönderildiği diğer kullanıcılar belirlenir.
- Gerekli durumlarda kullanıcı hesapları için koruyucu aksiyonlar alınır.

**6. Case Management**

- Olay kaydı oluşturulur.
- Gerçekleştirilen işlemler kaydedilir.
- SOC ekibine bildirim gönderilir.

**7. Analyst Review**

Analist otomatik işlemleri ve olayın sonuçlarını inceler.

Bu süreçte otomasyon, analistin yerini almak yerine onun daha hızlı ve tutarlı karar vermesine yardımcı olur.

---

## 10. SOAR ile Kullanılan Önemli Araçlar

SOAR alanında farklı üreticilerin sunduğu platformlar bulunmaktadır.

| Araç | Açıklama |
|---|---|
| Splunk SOAR | Güvenlik operasyonları için otomasyon, orchestration ve playbook platformu |
| Cortex XSOAR | Palo Alto Networks tarafından sunulan güvenlik otomasyonu ve olay müdahale platformu |
| IBM Security QRadar SOAR | Güvenlik olaylarının yönetimi ve müdahale süreçlerinin otomasyonu |
| Microsoft Sentinel | SIEM ve SOAR yeteneklerini bir araya getiren bulut tabanlı güvenlik platformu |
| Tines | Güvenlik ve IT iş akışları için otomasyon platformu |
| Shuffle | Açık kaynak SOAR ve güvenlik otomasyonu platformu |
| TheHive | Güvenlik olaylarının ve vaka yönetiminin gerçekleştirilmesini sağlayan platform |
| n8n | API ve iş akışı otomasyonu için kullanılabilen genel amaçlı platform |

**Not:** Bu araçların tamamı aynı kapsamda veya aynı ürün kategorisinde değildir. Örneğin TheHive vaka yönetimi, n8n ise genel iş akışı otomasyonu konusunda kullanılabilir. Her biri tek başına tam kapsamlı bir SOAR platformu olarak değerlendirilmemelidir.

---

## 11. SOAR'ın Avantajları

- Tekrarlayan güvenlik görevlerini otomatikleştirir.
- SOC analistlerinin operasyonel iş yükünü azaltır.
- Olay müdahale süreçlerini hızlandırabilir.
- Farklı güvenlik araçlarının birlikte çalışmasını sağlar.
- Standartlaştırılmış müdahale süreçleri oluşturur.
- Alert Enrichment işlemlerini otomatikleştirir.
- İnsan kaynaklı operasyonel hataları azaltabilir.
- Olayların takibini ve raporlanmasını kolaylaştırır.
- Güvenlik ekiplerinin daha karmaşık olaylara odaklanmasını sağlar.
- Otomasyon süreçlerinin ölçülebilir olmasına yardımcı olur.

---

## 12. SOAR'ın Sınırlamaları

SOAR güçlü bir otomasyon teknolojisi olsa da bazı sınırlamaları bulunmaktadır.

### 12.1. Integration Dependency

SOAR'ın etkinliği entegre edilen güvenlik araçlarına ve API yeteneklerine bağlıdır.

### 12.2. Incorrect Automation

Yanlış yapılandırılmış bir playbook hatalı müdahalelere neden olabilir.

Örneğin normal bir IP adresinin yanlışlıkla engellenmesi iş süreçlerini etkileyebilir.

### 12.3. False Positives

Yanlış pozitif alarmlar otomatik iş akışlarını gereksiz yere tetikleyebilir.

### 12.4. Maintenance

Playbook'ların, API bağlantılarının ve entegrasyonların düzenli olarak güncellenmesi gerekir.

### 12.5. Complexity

Çok sayıda güvenlik aracının entegre edilmesi ve karmaşık iş akışlarının oluşturulması teknik uzmanlık gerektirir.

### 12.6. Over-Automation

Her güvenlik olayının tamamen otomatik müdahaleyle sonuçlandırılması doğru değildir.

Özellikle kritik sistemleri etkileyen olaylarda insan onayı önemlidir.

---

## 13. SOAR Alanında Öğrenilmesi Gereken Konular

SOAR teknolojisini anlayabilmek ve SOC operasyonlarında kullanabilmek için aşağıdaki konulara hâkim olmak önemlidir.

### Security Operations

- SOC Processes
- Alert Triage
- Incident Response
- Incident Management
- Threat Intelligence
- IOC Analysis

### Automation

- Python
- REST API
- JSON
- Webhooks
- HTTP Requests
- Workflow Automation

### Security Platforms

- Splunk
- Microsoft Sentinel
- Splunk SOAR
- Cortex XSOAR
- Shuffle
- TheHive

### Detection and Response

- SIEM
- EDR
- XDR
- MITRE ATT&CK
- Detection Engineering
- Incident Response Playbooks

### Integration

- API Authentication
- API Keys
- OAuth
- Connectors
- Security Tool Integration

---

## 14. SOAR ile Yapılabilecek Örnek Projeler

SOAR öğrenirken teorik bilgilerin yanında uygulamalı projeler gerçekleştirmek oldukça önemlidir.

### Proje 1: Automated IP Reputation Checker

**Amaç:** Şüpheli IP adreslerini otomatik olarak araştırmak.

Kullanılabilecek araçlar:

- Shuffle
- VirusTotal API
- AbuseIPDB API
- Python

İş akışı:

1. Bir IP adresi sisteme gönderilir.
2. SOAR playbook'u tetiklenir.
3. IP adresi VirusTotal ve AbuseIPDB üzerinden sorgulanır.
4. Sonuçlar karşılaştırılır.
5. IP adresinin reputation bilgisi raporlanır.

### Proje 2: Automated Phishing Investigation

**Amaç:** Phishing e-postalarının analiz sürecini otomatikleştirmek.

Kullanılabilecek araçlar:

- Shuffle
- VirusTotal
- URLhaus
- Email Analysis Tools

İş akışı:

1. E-posta bilgileri alınır.
2. URL ve dosya ekleri çıkarılır.
3. URL reputation kontrol edilir.
4. Dosya hash değerleri sorgulanır.
5. Sonuçlar raporlanır.

### Proje 3: Automated Malware Hash Analysis

**Amaç:** Şüpheli dosyaların hash değerlerini otomatik olarak analiz etmek.

Kullanılabilecek araçlar:

- Shuffle
- VirusTotal API
- Python

İş akışı:

1. Şüpheli dosyanın hash değeri alınır.
2. VirusTotal API üzerinden sorgulanır.
3. Detection sonuçları elde edilir.
4. Dosya hakkında analiz raporu oluşturulur.
5. Sonuçlar güvenlik ekibine gönderilir.

### Proje 4: SIEM to SOAR Automated Response

**Amaç:** SIEM üzerinden gelen güvenlik alarmlarını SOAR ile otomatik olarak işlemek.

Kullanılabilecek araçlar:

- Splunk
- Shuffle
- Python
- Threat Intelligence API

İş akışı:

1. Splunk üzerinde bir güvenlik alarmı oluşturulur.
2. Alarm SOAR platformuna iletilir.
3. İlgili IOC değerleri çıkarılır.
4. Threat Intelligence sorgusu gerçekleştirilir.
5. Sonuçlara göre alarm zenginleştirilir.
6. Güvenlik ekibine bildirim gönderilir.

### Proje 5: Automated Incident Response

**Amaç:** Belirli güvenlik olaylarına karşı otomatik müdahale iş akışı oluşturmak.

Kullanılabilecek araçlar:

- Shuffle
- Wazuh
- TheHive
- Python

İş akışı:

1. Wazuh üzerinden güvenlik alarmı alınır.
2. Alarmın önem seviyesi kontrol edilir.
3. İlgili endpoint ve kullanıcı bilgileri toplanır.
4. Belirlenen koşullara göre müdahale başlatılır.
5. Olay TheHive üzerinde kayıt altına alınır.

**Güvenlik notu:** Gerçek sistemlerde otomatik engelleme veya izolasyon işlemleri uygulanmadan önce test ortamında doğrulama yapılmalıdır. Kritik müdahalelerde analist onayı kullanılmalıdır.

---

## 15. Sonuç

SOAR, modern SOC operasyonlarında otomasyon ve koordineli müdahale süreçlerinin önemli bir parçasıdır.

Farklı güvenlik araçlarının birbiriyle entegre çalışmasını sağlayarak tekrarlayan görevleri otomatikleştirir ve güvenlik olaylarına müdahale süreçlerinin daha verimli yürütülmesine yardımcı olur.

Özellikle SOC Analyst, Blue Team ve Detection Engineering alanlarında ilerlemek isteyen kişiler için SOAR'ın çalışma mantığını anlamak önemli bir yetkinliktir.

SOAR teknolojisini etkili kullanabilmek için yalnızca platformun arayüzünü öğrenmek yeterli değildir. API kullanımı, Python, JSON, SIEM, EDR, Threat Intelligence ve Incident Response konularında da bilgi sahibi olmak gerekir.

**Unutulmamalıdır ki SOAR'ın amacı güvenlik analistlerinin yerini almak değil, onların daha hızlı, tutarlı ve etkili güvenlik operasyonları gerçekleştirmesini sağlamaktır.**

---

## 16. References (Kaynaklar)

- [Splunk SOAR Documentation](https://docs.splunk.com/Documentation/SOAR)
- [Palo Alto Networks Cortex XSOAR](https://www.paloaltonetworks.com/cortex/cortex-xsoar)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [IBM Security QRadar SOAR](https://www.ibm.com/products/qradar-soar)
- [Shuffle Documentation](https://shuffler.io/docs)
- [TheHive Documentation](https://docs.strangebee.com/)
- [Tines Documentation](https://www.tines.com/docs/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [VirusTotal API Documentation](https://docs.virustotal.com/reference/overview)
- [AbuseIPDB API Documentation](https://docs.abuseipdb.com/)
