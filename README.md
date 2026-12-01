# TaskFlow – Görev ve Proje Yönetim Sistemi API

## Proje Hakkında

TaskFlow, görevlerin oluşturulması, listelenmesi, görüntülenmesi, güncellenmesi ve silinmesi işlemlerini gerçekleştirmek amacıyla geliştirilmiş bir REST API projesidir.

Proje, Node.js ve Express.js kullanılarak geliştirilmiştir.

## Proje Senaryosu

Bir yazılım şirketi, ekip içerisinde yürütülen projeleri, görevleri ve çalışanların sorumluluklarını takip etmekte zorluk yaşamaktadır. Görevlerin farklı ortamlarda tutulması, işlerin takibini ve çalışanlar arasındaki görev dağılımının yönetilmesini zorlaştırmaktadır.

Şirket, görevlerin merkezi bir sistem üzerinden oluşturulmasını, çalışanlara atanmasını, önceliklerinin belirlenmesini ve tamamlanma durumlarının takip edilmesini istemektedir.

Bu ihtiyacı karşılamak amacıyla TaskFlow isimli Görev ve Proje Yönetim Sistemi API'si geliştirilmiştir.

Sistem sayesinde proje yöneticileri ve ekip üyeleri:

- Yeni görevler oluşturabilir.
- Çalışanlara görev atayabilir.
- Görevlerin açıklamalarını ve önceliklerini belirleyebilir.
- Mevcut görevleri listeleyebilir.
- Belirli bir görevin ayrıntılarını görüntüleyebilir.
- Görevlerin bilgilerini ve durumlarını güncelleyebilir.
- Artık ihtiyaç duyulmayan görevleri silebilir.

### Örnek Kullanım Senaryosu

Bir yazılım şirketi yeni bir web uygulaması geliştirmektedir. Proje yöneticisi, backend geliştiricisine kullanıcı yönetimi API'sinin geliştirilmesi görevini atamak istemektedir.

1. Proje yöneticisi POST /tasks isteği ile yeni bir görev oluşturur. Görevin başlığını, açıklamasını, sorumlu çalışanını, önceliğini ve durumunu belirler.
2. GET /tasks isteği ile sistemdeki tüm görevleri listeler.
3. GET /tasks/:id isteği ile ilgili görevin ayrıntılarını görüntüler.
4. Çalışan göreve başladığında PUT /tasks/:id isteği ile görev durumunu günceller.
5. Görev tamamlandığında görev durumu yeniden güncellenir.
6. Artık ihtiyaç duyulmayan görevler DELETE /tasks/:id isteği ile sistemden silinir.

Tüm HTTP istekleri Logger Middleware aracılığıyla terminalde kayıt altına alınır.

Bu senaryo ile şirket içerisindeki görevlerin daha düzenli, takip edilebilir ve yönetilebilir bir yapıya kavuşturulması hedeflenmektedir.

## Kullanılan Teknolojiler

- Node.js
- Express.js
- JavaScript
- Postman

## Proje Yapısı

```text
taskflow/
├── routes/
│   └── tasks.js
├── index.js
├── package.json
├── package-lock.json
├── TaskFlow_Proje_Tanitim_Dokumani.docx
├── TaskFlow_Proje_Tanitim_Dokumani.pdf
└── README.md
```

## Kurulum

### Gerekli Paketlerin Yüklenmesi

1. VS Code içerisinde TaskFlow proje klasörünü açın.
2. Üst menüden Terminal → New Terminal seçeneğine tıklayın.
3. Açılan terminal PowerShell ise terminalin sağ üst kısmındaki profil menüsünden Command Prompt (CMD) seçeneğini seçin.
4. Açılan terminale aşağıdaki komutu yazıp Enter tuşuna basın:

```bash
npm install
```

Bu komut, package.json dosyasında belirtilen gerekli paketleri yükler.

Not: Komutun doğru çalışması için terminalin TaskFlow ana proje klasöründe açık olması gerekir.

## Çalıştırma

Projeyi çalıştırmak için VS Code içerisinde Terminal bölümünü açın ve aşağıdaki komutu girerek Enter tuşuna basın:

```bash
node index.js
```

Komut çalıştırıldığında TaskFlow API sunucusu aşağıdaki adreste aktif hâle gelecektir:

http://localhost:3000

Sunucu çalıştığı sürece terminal açık tutulmalıdır.

API istekleri Postman üzerinden gönderilebilir ve sonuçlar Postman aracılığıyla kontrol edilebilir.

Sunucuyu durdurmak için VS Code terminalinde Ctrl + C tuşlarına basabilirsiniz.

## API Endpointleri

| HTTP Method | Endpoint | Açıklama |
| --- | --- | --- |
| POST | /tasks | Yeni görev oluşturur. |
| GET | /tasks | Tüm görevleri listeler. |
| GET | /tasks/:id | ID ile görev getirir. |
| PUT | /tasks/:id | Görevi günceller. |
| DELETE | /tasks/:id | Görevi siler. |

## Veri Modeli

Görev kayıtlarında aşağıdaki bilgiler tutulmaktadır:

| Alan | Açıklama |
| --- | --- |
| id | Görevin benzersiz kimliği |
| title | Görevin başlığı |
| description | Görevin açıklaması |
| priority | Görevin önceliği |
| assignee | Görevden sorumlu çalışan |
| status | Görevin mevcut durumu |
| createdAt | Görevin oluşturulma tarihi |
| updatedAt | Görevin güncellenme tarihi |

## Logger Middleware

Logger Middleware, gelen HTTP isteklerinin metodunu, adresini ve tarih-saat bilgisini terminale yazdırır.

Middleware, görev rotalarından önce çalışarak gelen isteklerin takip edilmesini sağlar.

## Veri Saklama

Görev verileri uygulama içerisinde geçici olarak bir JavaScript dizisinde tutulmaktadır. Sunucu yeniden başlatıldığında oluşturulan görevler sıfırlanır.

## Test

API endpointleri Postman kullanılarak test edilmiştir.

- Görev oluşturma
- Tüm görevleri listeleme
- ID ile görev görüntüleme
- Görev güncelleme
- Görev silme
- Silinen göreve yeniden erişim kontrolü

Görev oluşturma, listeleme, detay görüntüleme, güncelleme ve silme işlemleri başarıyla çalışmaktadır.

Silinen göreve erişildiğinde 404 Not Found (Görev Bulunamadı.) yanıtı alınmaktadır.

## Proje Tanıtım Dokümanları

Projenin amacı, senaryosu, kullanılan teknolojiler, sistem yapısı ve API işlemleri aşağıdaki dokümanlarda açıklanmıştır.

- [Proje Tanıtım Dokümanı (PDF)](TaskFlow_Proje_Tanitim_Dokumani.pdf)
- [Proje Tanıtım Dokümanı (Word)](TaskFlow_Proje_Tanitim_Dokumani.docx)

## Sonuç

TaskFlow, bir yazılım şirketinin ekip içerisindeki görev yönetimi ihtiyaçlarını karşılamak amacıyla geliştirilmiş bir REST API uygulamasıdır.

Proje kapsamında Node.js, Express.js, REST API, CRUD operasyonları, Routing, Logger Middleware ve Postman ile API testi uygulamalı olarak gerçekleştirilmiştir.