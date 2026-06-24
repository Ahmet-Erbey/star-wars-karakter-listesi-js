# Star Wars Karakter Listesi (JS-9320P)

## 📌 Proje Hakkında

Bu proje, JavaScript kullanılarak geliştirilmiş dinamik bir **Star Wars karakter listeleme uygulamasıdır**.

Uygulamada karakterler başlangıçta ekranda görünmez ve kullanıcı butona tıkladığında veri setinden çekilerek ekrana dinamik olarak oluşturulur.

Amaç, JavaScript DOM manipulation, event handling ve dynamic HTML oluşturma mantığını öğrenmektir.

---

## 🎯 Projenin Amacı

Bu proje ile amaçlananlar:

- JavaScript array (veri seti) kullanımı
- DOM üzerinden HTML element oluşturma
- Template literals kullanımı
- Event handling (click events)
- Dinamik render mantığını öğrenmek
- UI elementlerini JavaScript ile oluşturmak

---

## ⭐ Uygulama Özellikleri

- Başlangıçta karakterler ekranda görünmez
- “Karakterleri Göster” butonu ile tüm karakterler listelenir
- “Karakterleri Gizle” butonu ile liste kaldırılır
- Her karakter Bootstrap card olarak gösterilir
- Kartlar JavaScript ile dinamik oluşturulur
- Toggle (aç/kapa) buton sistemi

---

## 🧠 Kullanılan JavaScript Konuları

- Array iterasyonu (loop / forEach)
- DOM manipulation
- innerHTML kullanımı
- createElement mantığı
- Template literals (`${}`)
- Event listener
- Fonksiyon yapısı
- Remove element işlemleri

---

## 🧩 Uygulama Mantığı

1. Veri seti JavaScript içinde array olarak tutulur
2. Sayfa açıldığında hiçbir karakter gösterilmez
3. Butona tıklanınca:
   - Bir `row` div oluşturulur
   - Her karakter için Bootstrap card oluşturulur
   - Card’lar row içine eklenir
4. Tekrar tıklanınca:
   - Oluşturulan row tamamen silinir
   - Buton tekrar “Göster” moduna döner

---

## 🛠️ Kullanılan Teknolojiler

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Bootstrap 5

---

## 📁 Proje Yapısı

```
project/
│
├── index.html
├── style.css
├── script.js
└── README.md
``` id="r4"

---

## 🚀 Kurulum

1. Projeyi indir veya clone’la
2. index.html dosyasını aç
3. Herhangi bir kurulum gerekmez

---

## 📚 Öğrenilen Konular

- DOM manipulation
- Dynamic HTML creation
- Template literals
- Event handling
- Array loop mantığı
- UI toggle sistemi

---

## 💡 Geliştirme Fikri

Bu proje ileride:

- API (gerçek Star Wars API) ile bağlanabilir
- Filtreleme sistemi eklenebilir
- Arama barı eklenebilir
- Favorilere ekleme yapılabilir

---

## 👤 Geliştirici

Ahmet Erbey