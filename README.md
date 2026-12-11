# 🎬 SineMatch – Dizi ve Film Severleri Buluşturan Sosyal Platform

**SineMatch**, izledikleri diziler ve filmler hakkında konuşacak, fikir alışverişinde bulunacak ve tartışacak birilerini bulmakta zorlanan izleyicileri ortak zevkler etrafında bir araya getiren **ASP.NET Core MVC** tabanlı bir sosyal etkileşim platformudur.

> **Ders:Web Teknolojileri ve Programlama  
> **Kurum: Isparta Uygulamalı Bilimler Üniversitesi – Bilgisayar Mühendisliği Bölümü

---

## ✨ Temel Özellikler

* **İzleme Listeleri ve Profil Yönetimi:** Kullanıcılar izledikleri, favorilerine ekledikleri veya izlemek istedikleri dizi ve filmleri profillerinde listeleyebilir.
* **Akıllı Eşleştirme Sistemi:** Sistem, kullanıcıların izleme geçmişlerini analiz ederek aynı dizi veya filmi izlemiş kullanıcıları eşleştirir.
* **Birebir Özel Sohbet:** Eşleşen kullanıcılar kendi aralarında özel mesajlaşma başlatarak izledikleri yapımlar üzerine doğrudan sohbet edebilir.
* **Dizi/Film Tartışma Odaları:** Her yapım için oluşturulan tartışma alanlarında senaryo, karakter gelişimleri, final ve teoriler üzerine başlık açılabilir, yorum yapılabilir ve puanlama gerçekleştirilebilir.
* **Admin Paneli:** Dizi/film kataloğu, türler, kullanıcı hesapları, tartışma odaları ve yorumlar yönetici paneli üzerinden merkezi olarak yönetilir.

---

## 🛠️ Kullanılan Teknolojiler ve Mimari

* **Backend:** C#, ASP.NET Core MVC (.NET 9), Entity Framework Core (Code First), ASP.NET Core Identity, Dependency Injection
* **Veritabanı:** Microsoft SQL Server (MS SQL)
* **Frontend:** HTML5, CSS3, Bootstrap, JavaScript, jQuery, jQuery DataTables, SweetAlert
* **MVC Yapıları:** Area (Admin/Public ayrımı), ViewComponent, Custom Html Helper, Custom Tag Helper, Server & Client Side Validation, Server Side Paging

---

## 👥 Proje Ekibi

| Ekip Üyesi | Sorumluluk Alanı |
| :--- | :--- |
| **Esma Nur Demir** | Backend mimarisi, veritabanı tasarımı ve kimlik doğrulama |
| **Fatma Saliha Urat** | Frontend geliştirme, kullanıcı arayüzü ve tartışma ekranları |
| **Ali Karahan** | Eşleştirme algoritması, birebir sohbet modülü ve admin paneli |

---

## 🚀 Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
  git clone https://github.com/Fatmasalihaurat/SineMatch.git
   cd SineMatch
