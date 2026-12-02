#  EDR (Endpoint Detection and Response)

## 1. EDR Nedir?

**EDR (Endpoint Detection and Response)**, uç nokta cihazlarında meydana gelen şüpheli aktiviteleri sürekli izleyen, tehditleri tespit eden, analiz edilmesini sağlayan ve güvenlik ekiplerinin bu tehditlere müdahale etmesine yardımcı olan bir siber güvenlik teknolojisidir.

EDR çözümleri; bilgisayarlar, sunucular, dizüstü bilgisayarlar ve diğer uç nokta sistemlerinde gerçekleşen aktiviteleri takip ederek olası saldırıların erken aşamada belirlenmesini amaçlar.

Geleneksel antivirüs çözümleri çoğunlukla bilinen zararlı yazılımları tespit etmeye odaklanırken EDR, sistem üzerindeki davranışları da analiz eder. Böylece yalnızca bilinen zararlı dosyaların değil, şüpheli davranışlar sergileyen süreçlerin ve saldırı tekniklerinin de belirlenmesine yardımcı olur.

EDR'nin temel amacı üç ana faaliyet üzerine kuruludur:

- **Detection:** Şüpheli aktivitelerin ve tehditlerin tespit edilmesi.
- **Investigation:** Tespit edilen aktivitelerin incelenmesi ve saldırının anlaşılması.
- **Response:** Tehdide müdahale edilmesi ve etkisinin sınırlandırılması.

Kısacası EDR, bir sistemde yalnızca zararlı yazılım bulunup bulunmadığını kontrol etmez. Sistem içerisinde neler gerçekleştiğini anlamaya ve olası saldırılara karşı aksiyon almaya yardımcı olur.

---

## 2. Endpoint (Uç Nokta) Nedir?

Endpoint, bir kurumun ağına veya bilgi sistemlerine bağlanan ve kullanıcılar ya da servisler tarafından kullanılan cihazları ifade eder.

Örnek endpoint cihazları:

- Windows bilgisayarlar
- Linux sunucular
- macOS cihazlar
- Kurumsal dizüstü bilgisayarlar
- Sanal makineler
- Bazı mobil cihazlar

Endpoint cihazları saldırganlar için önemli hedeflerdir. Çünkü saldırganlar bu cihazlar üzerinden sisteme erişebilir, zararlı yazılım çalıştırabilir, kimlik bilgilerini ele geçirebilir ve ağ içerisinde yatay hareket gerçekleştirebilir.

EDR teknolojisi bu cihazlarda gerçekleşen aktiviteleri takip ederek saldırıların görünür hale gelmesini sağlar.

---

## 3. EDR Nasıl Çalışır?

EDR çözümleri genel olarak sürekli izleme, veri toplama, analiz, tehdit tespiti ve müdahale süreçlerinden oluşur.

### 3.1. Data Collection (Veri Toplama)

EDR, korunan endpoint cihazlarından güvenlik açısından anlamlı telemetri verileri toplar.

Toplanabilecek veri türleri:

| Veri Türü | Açıklama |
|---|---|
| Process Creation | Sistemde başlatılan süreçler |
| Process Termination | Sonlandırılan süreçler |
| Network Connections | Kurulan ağ bağlantıları |
| File Activities | Dosya oluşturma, değiştirme ve silme işlemleri |
| Registry Activities | Windows Registry değişiklikleri |
| User Logons | Kullanıcı oturum açma ve kapatma aktiviteleri |
| Command Line | Çalıştırılan komutların parametreleri |
| Parent-Child Process | Süreçler arasındaki ebeveyn-çocuk ilişkileri |
| Memory Activities | Bellek üzerindeki şüpheli işlemler |

Bu veriler sayesinde güvenlik analistleri bir cihazda hangi işlemlerin gerçekleştiğini daha detaylı inceleyebilir.

### 3.2. Behavioral Analysis (Davranış Analizi)

EDR çözümleri yalnızca dosya imzalarına dayanmaz. Sistem üzerindeki davranışları da analiz eder.

Örneğin:

- PowerShell üzerinden şüpheli komutların çalıştırılması.
- Bir uygulamanın beklenmedik şekilde CMD başlatması.
- Bir sürecin başka bir sürecin belleğine erişmeye çalışması.
- Kısa sürede çok sayıda dosyanın değiştirilmesi.
- Normalde internet bağlantısı kurmayan bir uygulamanın dış IP adresleriyle iletişim kurması.
- Şüpheli bir işlemin kullanıcı yetkilerini yükseltmeye çalışması.

Bu davranışlar tek başlarına kesin olarak saldırı anlamına gelmez. Ancak diğer olaylarla ilişkilendirildiklerinde önemli tehdit göstergeleri oluşturabilirler.

### 3.3. Threat Detection (Tehdit Tespiti)

Toplanan telemetri verileri çeşitli analiz ve tespit mekanizmalarından geçirilir.

EDR çözümlerinde kullanılabilen yöntemler:

- Signature-Based Detection
- Behavioral Detection
- Heuristic Analysis
- Machine Learning
- Threat Intelligence
- Rule-Based Detection
- Anomaly Detection

Bu yöntemler bilinen tehditlerin yanı sıra daha önce görülmemiş veya farklı yöntemlerle gerçekleştirilen şüpheli aktivitelerin tespit edilmesine yardımcı olur.

### 3.4. Investigation (İnceleme)

Bir tehdit tespit edildiğinde EDR, analistin olayı daha detaylı incelemesine yardımcı olacak bilgiler sunar.

Analist şu sorulara cevap arar:

- Hangi cihaz etkilendi?
- Hangi kullanıcı hesabı kullanıldı?
- Şüpheli işlemi hangi süreç başlattı?
- İşlem hangi komutlarla çalıştırıldı?
- Hangi IP adresleriyle iletişim kuruldu?
- Başka dosyalar etkilendi mi?
- Saldırı başka cihazlara yayıldı mı?
- Saldırının başlangıç noktası neydi?

Process Tree, Event Timeline ve Endpoint Timeline gibi görünümler bu incelemelerde oldukça önemlidir.

### 3.5. Response (Müdahale)

Tehdit doğrulandığında EDR üzerinden çeşitli müdahale işlemleri gerçekleştirilebilir.

Örnek müdahaleler:

- **Isolate Device:** Etkilenen cihazı ağdan izole etmek.
- **Kill Process:** Şüpheli veya zararlı süreci sonlandırmak.
- **Quarantine File:** Zararlı dosyayı karantinaya almak.
- **Block Indicator:** Belirli bir dosya hash değerini, IP adresini veya başka bir göstergeyi engellemek.
- **Collect Investigation Package:** Daha detaylı analiz için inceleme verilerini toplamak.

Bazı müdahaleler analist tarafından manuel olarak gerçekleştirilirken bazıları belirli koşullar altında otomatikleştirilebilir.

---

## 4. EDR Mimarisi

Tipik bir EDR mimarisi aşağıdaki bileşenlerden oluşur:

### 4.1. Endpoint Agent / Sensor

Korunan cihaza kurulan yazılım bileşenidir.

Görevleri:

- Sistem aktivitelerini izlemek.
- Process ve network bilgilerini toplamak.
- Dosya ve sistem değişikliklerini takip etmek.
- Güvenlik telemetrisini merkezi platforma iletmek.
- Platformdan gelen müdahale komutlarını uygulamak.

### 4.2. Central Management Console

Güvenlik ekiplerinin EDR sistemini merkezi olarak yönettiği arayüzdür.

Bu arayüz üzerinden:

- Cihazlar takip edilir.
- Güvenlik uyarıları incelenir.
- Olaylar araştırılır.
- Detection kuralları yönetilir.
- Müdahale işlemleri gerçekleştirilir.
- Güvenlik raporları oluşturulur.

### 4.3. Analytics and Detection Engine

Toplanan verileri analiz ederek şüpheli davranışları belirlemeye yardımcı olan bileşendir.

Davranış analizi, kurallar, tehdit istihbaratı ve makine öğrenmesi gibi yöntemlerden yararlanabilir.

### 4.4. Response Engine

Tespit edilen tehditlere karşı müdahale işlemlerinin gerçekleştirilmesini sağlar.

Örneğin bir cihazın ağdan izole edilmesi veya zararlı bir sürecin sonlandırılması bu bileşen üzerinden gerçekleştirilebilir.

### Genel EDR Akışı

```text
        ENDPOINT DEVICE
              |
              v
       EDR Agent / Sensor
              |
              v
       Telemetry Collection
              |
              v
      Central EDR Platform
              |
              v
       Detection & Analytics
              |
              v
         Alert Generation
              |
              v
          Investigation
              |
              v
       Security Analyst (SOC)
              |
              v
       Response & Remediation
```

Not: Bu şema genel bir EDR mimarisini temsil eder. Gerçek ürünlerde bileşenlerin yerleşimi, veri işleme yöntemleri ve mimari farklılık gösterebilir.

---

## 5. EDR ve Geleneksel Antivirüs Arasındaki Fark

EDR ve antivirüs çözümleri birbirinin alternatifi olmak zorunda değildir. Birbirlerini tamamlayan güvenlik katmanları olarak değerlendirilebilirler.

| Özellik | Traditional Antivirus | EDR |
|---|---|---|
| Temel Amaç | Zararlı yazılımları tespit etmek ve engellemek | Tehditleri tespit etmek, araştırmak ve müdahale etmek |
| Signature Detection | Kullanılır | Kullanılabilir |
| Behavioral Analysis | Ürüne göre değişir | Temel yeteneklerinden biridir |
| Process Monitoring | Sınırlı veya ürüne bağlı | Gelişmiş telemetri sağlar |
| Threat Investigation | Sınırlı | Gelişmiş inceleme imkânı |
| Incident Response | Ürüne bağlı | Manuel ve otomatik müdahale |
| Threat Hunting | Genellikle sınırlı | Gelişmiş ürünlerde desteklenir |
| Attack Visibility | Sınırlı | Daha detaylı uç nokta görünürlüğü |

**Önemli:** Modern antivirüs ürünleri de davranış analizi ve bulut tabanlı tehdit tespiti gibi özelliklere sahip olabilir. Bu nedenle ayrım yalnızca kullanılan tespit yöntemine göre yapılmamalıdır.

---

## 6. EDR, EPP, XDR ve SIEM Arasındaki Farklar

Siber güvenlik operasyonlarında bu kavramlar sıklıkla birlikte kullanılır.

### 6.1. EPP (Endpoint Protection Platform)

EPP, uç nokta cihazlarını tehditlerden korumaya odaklanan güvenlik platformudur.

Temel amacı tehditlerin sisteme girişini önlemektir.

Örnek yetenekler:

- Antivirus
- Anti-malware
- Exploit Prevention
- Application Control
- Firewall
- Attack Surface Reduction

### 6.2. EDR (Endpoint Detection and Response)

EDR, uç noktalarda meydana gelen şüpheli aktiviteleri tespit etmeye, araştırmaya ve müdahale etmeye odaklanır.

### 6.3. XDR (Extended Detection and Response)

XDR, yalnızca endpoint cihazlarına odaklanmaz. Farklı güvenlik katmanlarından gelen verileri birleştirerek daha geniş bir tehdit görünürlüğü sağlamayı amaçlar.

Veri kaynakları şunları içerebilir:

- Endpoint
- Network
- Email
- Cloud
- Identity
- Server

### 6.4. SIEM (Security Information and Event Management)

SIEM, farklı sistemlerden ve güvenlik araçlarından gelen logları merkezi olarak toplar, ilişkilendirir ve analiz eder.

Örnek kaynaklar:

- Windows Event Logs
- Linux Logs
- Firewall Logs
- DNS Logs
- EDR Alerts
- Authentication Logs
- Cloud Logs

### Karşılaştırma

| Teknoloji | Temel Odak |
|---|---|
| EPP | Endpoint koruması ve tehdit önleme |
| EDR | Endpoint tehdit tespiti ve müdahalesi |
| XDR | Birden fazla güvenlik katmanında tehdit tespiti ve müdahalesi |
| SIEM | Merkezi log toplama, korelasyon ve analiz |

### EDR ve SIEM Birlikte Nasıl Çalışır?

EDR, endpoint cihazlarında gerçekleşen aktiviteleri izler ve şüpheli durumları tespit eder.

SIEM ise EDR'den gelen uyarıları diğer log kaynaklarıyla ilişkilendirebilir.

Örneğin:

1. EDR, bir bilgisayarda şüpheli PowerShell aktivitesi tespit eder.
2. SIEM, ilgili EDR uyarısını alır.
3. SIEM, aynı kullanıcıya ait başarısız oturum açma kayıtlarını inceler.
4. Firewall loglarında şüpheli dış bağlantılar araştırılır.
5. SOC analisti tüm verileri birleştirerek olayın kapsamını değerlendirir.

Bu entegrasyon, saldırının daha geniş bir perspektiften incelenmesini sağlar.

---

## 7. EDR'nin Tespit Edebileceği Tehditler

EDR çözümleri birçok farklı saldırı davranışının tespit edilmesine yardımcı olabilir.

### 7.1. Malware Execution

Sistemde zararlı yazılım çalıştırılması.

Örnek:
- Şüpheli bir executable dosyasının çalıştırılması.
- Zararlı bir script'in PowerShell üzerinden yürütülmesi.

### 7.2. Ransomware Activity

Fidye yazılımı aktiviteleri.

Örnek:
- Çok sayıda dosyanın kısa sürede değiştirilmesi.
- Dosya uzantılarının toplu olarak değiştirilmesi.
- Dosyalara erişimin engellenmesi.
- Gölge kopyaların silinmeye çalışılması.

### 7.3. Process Injection

Bir sürecin başka bir sürecin bellek alanına kod yerleştirmeye veya yürütme akışını değiştirmeye çalışması.

Bu teknik saldırganlar tarafından zararlı kodu gizlemek veya mevcut süreçler üzerinden çalıştırmak amacıyla kullanılabilir.

### 7.4. Credential Theft

Kullanıcı kimlik bilgilerinin ele geçirilmeye çalışılması.

Örnek:
- LSASS sürecine şüpheli erişim.
- Credential dumping aktiviteleri.
- Kimlik bilgilerini hedefleyen araçların çalıştırılması.

### 7.5. Persistence

Saldırganın sistem üzerinde kalıcılık sağlamaya çalışması.

Örnek:
- Şüpheli Registry Run Key değişiklikleri.
- Scheduled Task oluşturulması.
- Yeni servis oluşturulması.
- Startup klasörüne dosya eklenmesi.

### 7.6. Lateral Movement

Saldırganın ele geçirdiği bir sistemden başka sistemlere geçiş yapması.

Örnek:
- SMB üzerinden uzak sistemlere erişim.
- PsExec kullanımı.
- Uzak PowerShell oturumları.
- Şüpheli uzak oturum açma aktiviteleri.

---

## 8. MITRE ATT&CK ve EDR İlişkisi

MITRE ATT&CK, saldırganların kullandığı taktik ve teknikleri sınıflandıran bir bilgi tabanıdır.

EDR çözümleri, tespit edilen aktiviteleri MITRE ATT&CK teknikleriyle ilişkilendirerek analistlere saldırının hangi aşamada olabileceğini anlamaları konusunda yardımcı olabilir.

Örnek teknikler:

| Technique ID | Technique | Açıklama |
|---|---|---|
| T1059.001 | PowerShell | PowerShell üzerinden komut çalıştırılması |
| T1055 | Process Injection | Süreçlere kod enjekte edilmesi |
| T1003 | OS Credential Dumping | İşletim sisteminden kimlik bilgisi elde edilmesi |
| T1053.005 | Scheduled Task | Zamanlanmış görevler aracılığıyla kalıcılık |
| T1021.002 | SMB/Windows Admin Shares | SMB üzerinden uzak sistemlere erişim |
| T1547.001 | Registry Run Keys / Startup Folder | Başlangıç mekanizmalarıyla kalıcılık |

MITRE ATT&CK eşleştirmesi, SOC analistlerinin tespitleri standart bir çerçevede değerlendirmesine yardımcı olur.

Ancak bir alarmın belirli bir ATT&CK tekniğiyle eşleşmesi, tek başına saldırının kesin olarak gerçekleştiğini kanıtlamaz.

---

## 9. SOC Analyst İçin EDR Kullanımı

EDR, SOC operasyonlarında önemli bir araçtır.

Bir SOC analisti EDR üzerinden gelen alarmları değerlendirerek güvenlik olaylarının gerçek bir tehdit olup olmadığını anlamaya çalışır.

### Örnek SOC Investigation Senaryosu

**Senaryo:** Bir endpoint üzerinde şüpheli PowerShell aktivitesi tespit edildi.

Analistin izleyeceği süreç:

**1. Alert Analysis**

- Alarmın adı incelenir.
- Alarmın önem seviyesi kontrol edilir.
- Etkilenen cihaz belirlenir.
- İlgili kullanıcı hesabı incelenir.

**2. Process Investigation**

- PowerShell sürecinin komut satırı incelenir.
- Parent Process kontrol edilir.
- Process Tree analiz edilir.
- İşlemin hangi uygulama tarafından başlatıldığı araştırılır.

**3. Network Investigation**

- Sürecin bağlantı kurduğu IP adresleri incelenir.
- DNS sorguları kontrol edilir.
- Şüpheli dış bağlantılar araştırılır.
- Gerekirse IP ve domain itibar analizi yapılır.

**4. File Investigation**

- İlgili dosyaların hash değerleri alınır.
- Dosyalar VirusTotal gibi kaynaklarda araştırılır.
- Şüpheli dosya oluşturma ve değiştirme aktiviteleri kontrol edilir.

**5. Incident Assessment**

- Aktivitenin normal mi yoksa şüpheli mi olduğu değerlendirilir.
- False Positive ihtimali incelenir.
- Etkilenen diğer cihazlar araştırılır.
- Olayın kapsamı belirlenir.

**6. Response**

Tehdit doğrulanırsa:

- Şüpheli süreç sonlandırılır.
- Zararlı dosya karantinaya alınır.
- Gerekirse cihaz izole edilir.
- İlgili IoC değerleri engellenir.
- Olay dokümante edilir.

---

## 10. EDR ile Kullanılan Önemli Araçlar

EDR alanında karşılaşılabilecek bazı önemli ürünler ve teknolojiler:

| Araç | Açıklama |
|---|---|
| Microsoft Defender for Endpoint | Microsoft'un endpoint detection and response platformu |
| CrowdStrike Falcon | Endpoint güvenliği ve tehdit tespiti platformu |
| SentinelOne Singularity | Endpoint koruma, tespit ve müdahale platformu |
| Sophos Intercept X | Endpoint güvenlik ve tehdit müdahale çözümü |
| Cortex XDR | Palo Alto Networks tarafından sunulan genişletilmiş tespit ve müdahale platformu |
| Wazuh | Açık kaynak güvenlik izleme ve XDR özellikleri sunan platform |
| Sysmon | Windows sistemlerinde ayrıntılı olay telemetrisi sağlayan Microsoft aracı |
| Velociraptor | Endpoint dijital adli inceleme ve olay müdahalesi için kullanılan araç |

**Not:** Sysmon tek başına bir EDR çözümü değildir. Ancak EDR benzeri tespit ve inceleme süreçlerinde kullanılabilecek önemli endpoint telemetrisi sağlar.

Benzer şekilde Wazuh da ticari EDR ürünleriyle birebir aynı mimariye sahip değildir. Endpoint izleme, tehdit tespiti ve müdahale yetenekleri sunan bir güvenlik platformudur.

---

## 11. EDR'nin Avantajları

- Endpoint cihazlarında daha geniş görünürlük sağlar.
- Şüpheli davranışların tespit edilmesine yardımcı olur.
- Saldırıların araştırılmasını kolaylaştırır.
- Olaylara daha hızlı müdahale edilmesini sağlar.
- Process ve network aktivitelerinin ilişkilendirilmesini destekler.
- Threat Hunting faaliyetlerine yardımcı olur.
- Otomatik müdahale süreçleriyle operasyonel yükü azaltabilir.
- MITRE ATT&CK teknikleriyle ilişkilendirilmiş tespitler sunabilir.

---

## 12. EDR'nin Sınırlamaları

EDR güçlü bir güvenlik teknolojisi olsa da tek başına tüm siber güvenlik risklerini ortadan kaldıramaz.

Dikkat edilmesi gereken noktalar:

- Her saldırı davranışı doğru şekilde tespit edilemeyebilir.
- Yanlış pozitif (False Positive) alarmlar oluşabilir.
- Yanlış negatif (False Negative) durumları yaşanabilir.
- Sensörün bulunmadığı cihazlarda görünürlük azalabilir.
- Yanlış yapılandırma tespit kalitesini düşürebilir.
- Saldırganlar EDR sensörlerini devre dışı bırakmaya veya atlatmaya çalışabilir.
- Çok fazla alarm analistlerin iş yükünü artırabilir.
- EDR'nin topladığı telemetri miktarı depolama ve performans gereksinimleri oluşturabilir.

Bu nedenle EDR; SIEM, Firewall, IAM, Network Security ve diğer güvenlik katmanlarıyla birlikte değerlendirilmelidir.

---

## 13. EDR Alanında Öğrenilmesi Gereken Konular

EDR teknolojisini daha iyi anlayabilmek ve SOC operasyonlarında kullanabilmek için aşağıdaki konulara hâkim olmak önemlidir.

**Windows Internals**
- Process ve Thread yapısı
- Windows Registry
- Windows Services
- Windows Event Logs
- LSASS
- PowerShell
- Windows Authentication

**Endpoint Telemetry**
- Process Creation
- Process Tree
- Network Connections
- File Events
- Registry Events
- Command Line Analysis

**Detection Engineering**
- Behavioral Detection
- Sigma Rules
- YARA
- MITRE ATT&CK
- Detection Logic
- False Positive Analysis

**Incident Response**
- Alert Triage
- Threat Investigation
- Endpoint Isolation
- Malware Analysis
- IOC Analysis
- Threat Hunting

---

## 14. Sonuç

EDR, modern siber güvenlik operasyonlarının önemli bileşenlerinden biridir.

Geleneksel güvenlik yaklaşımlarının aksine yalnızca tehditleri engellemeye değil, sistemlerde gerçekleşen aktivitelerin izlenmesine, şüpheli davranışların tespit edilmesine, olayların araştırılmasına ve gerektiğinde müdahale edilmesine odaklanır.

Özellikle SOC Analyst, Blue Team ve Detection Engineering alanlarında çalışan veya bu alanlarda uzmanlaşmak isteyen kişiler için EDR'nin çalışma mantığını anlamak önemli bir yetkinliktir.

EDR teknolojisini etkili kullanabilmek için yalnızca araç arayüzünü öğrenmek yeterli değildir. Windows Internals, process davranışları, network aktiviteleri, log analizi, MITRE ATT&CK ve incident response süreçleri de birlikte öğrenilmelidir.

**Unutulmamalıdır ki etkili bir tehdit tespiti, yalnızca bir alarmın görülmesiyle değil, o alarmın arkasındaki davranışın doğru analiz edilmesiyle mümkündür.**

---

## 15. References (Kaynaklar)

- [Microsoft – What is Endpoint Detection and Response (EDR)?](https://www.microsoft.com/en-us/security/business/security-101/what-is-edr-endpoint-detection-response)
- [Microsoft Learn – Overview of Endpoint Detection and Response](https://learn.microsoft.com/en-us/defender-endpoint/overview-endpoint-detection-response)
- [Microsoft Learn – Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST – Cybersecurity Resources](https://www.nist.gov/cybersecurity)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Velociraptor Documentation](https://docs.velociraptor.app/)

---

**Tags:** `#CyberSecurity` `#EDR` `#EndpointSecurity` `#BlueTeam` `#SOC` `#DetectionEngineering` `#MITREATTACK`
