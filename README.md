# 🚀 Inventra

> Modern .NET teknolojileri kullanılarak geliştirilen, yapay zekâ destekli Envanter ve Stok Yönetim Sistemi.

Inventra; kurumsal envanter süreçlerini dijital ortamda yönetmek amacıyla geliştirilmiş, Onion Architecture prensiplerini temel alan modern bir stok yönetim uygulamasıdır.

Proje yalnızca temel CRUD işlemlerini değil; CQRS, Event-Driven Architecture, gerçek zamanlı bildirimler ve yapay zekâ destekli analizler gibi güncel yazılım yaklaşımlarını da uygulamalı olarak içermektedir.

---

# ✨ Öne Çıkan Özellikler

* 📦 Ürün Yönetimi
* 🏢 Depo Yönetimi
* 🤝 Tedarikçi Yönetimi
* 📊 Stok Yönetimi
* 🔄 Stok Hareketleri
* 🛒 Satın Alma Siparişleri
* 🔔 SignalR ile gerçek zamanlı bildirimler
* 🤖 OpenAI destekli satın alma analizi
* 📝 Audit Log altyapısı
* ✅ FluentValidation Pipeline
* ⚠️ Global Exception Middleware
* 📈 Dashboard ve raporlama ekranları

---

# 📸 Ekran Görüntüleri

## Dashboard

Inventra yönetim paneli üzerinden ürün, depo, tedarikçi, stok hareketleri ve kritik stok bilgileri takip edilebilir.

<img width="1788" height="1536" alt="1781787642702" src="https://github.com/user-attachments/assets/e084f805-6914-416a-8732-95807dab1ea7" />


## Audit Logları

Sistemde gerçekleştirilen işlemler kullanıcı, olay ve tarih bilgileriyle kayıt altına alınmaktadır.

<img width="1714" height="1536" alt="1781787642011" src="https://github.com/user-attachments/assets/ebc61bad-c9a4-4735-8b2d-1b693321ab68" />


## RabbitMQ Management

RabbitMQ Management Paneli üzerinden mesajlaşma altyapısı, bağlantılar, kanallar, exchange ve queue bilgileri takip edilebilmektedir.

<img width="1655" height="1536" alt="1781787641907" src="https://github.com/user-attachments/assets/7c12056f-752b-4a74-8cc8-55a96d3420c0" />


## Seq - Structured Logging

Seq üzerinden uygulamanın log kayıtları, HTTP istekleri, CQRS işlemleri ve sistem aktiviteleri izlenebilmektedir.

<img width="2048" height="1052" alt="1781787642532" src="https://github.com/user-attachments/assets/e784aaf7-b695-4467-8573-7b0053220e8a" />


---

# 🏗️ Kullanılan Teknolojiler

## Backend

* ASP.NET Core 9
* Minimal API
* Entity Framework Core
* SQL Server
* MediatR
* CQRS
* FluentValidation
* Mapster
* Repository Pattern
* Unit of Work Pattern
* Result Pattern
* Onion Architecture

## Frontend

* ASP.NET Core MVC
* Razor Views
* Bootstrap 5
* HttpClient

## Messaging & AI

* SignalR
* RabbitMQ
* MassTransit
* OpenAI API

## Logging & Monitoring

* Seq
* Structured Logging
* RabbitMQ Management

---

# 📁 Proje Yapısı

```text
Inventra.API
Inventra.Application
Inventra.Domain
Inventra.Persistence
Inventra.WebUI
```

## Domain

* Entity'ler
* Enum'lar
* Domain modelleri

## Application

* CQRS
* MediatR
* Validation
* Repository Abstractions
* Unit of Work
* Result Pattern

## Persistence

* Entity Framework Core
* Repository Implementasyonları
* DbContext
* Entity Configurations
* Audit Interceptor

## API

* Minimal API
* OpenAPI
* Scalar
* Middleware

## WebUI

* ASP.NET Core MVC
* Razor Views
* Dashboard
* Yönetim Panelleri

---

# 📦 Modüller

## Ürün Yönetimi

* Ürün oluşturma
* Güncelleme
* Silme
* Listeleme
* Detay görüntüleme

## Depo Yönetimi

* Depo oluşturma
* Güncelleme
* Silme
* Listeleme

## Tedarikçi Yönetimi

* Tedarikçi oluşturma
* Güncelleme
* Silme
* Listeleme

## Stok Yönetimi

* Stock In
* Stock Out
* Warehouse Transfer
* Stok sorgulama

## Stok Hareketleri

* Hareket geçmişi
* Giriş
* Çıkış
* Transfer hareketleri

## Satın Alma Siparişleri

* Sipariş oluşturma
* Onaylama
* Tamamlama
* Sipariş durum yönetimi
* Yapay zekâ destekli satın alma analizi

## Dashboard

* Toplam ürün
* Toplam depo
* Toplam tedarikçi
* Toplam stok
* Kritik stoklar
* Son stok hareketleri
* Bekleyen siparişler

---

# 🤖 Yapay Zekâ Analizi

Inventra, OpenAI entegrasyonu sayesinde satın alma siparişlerini analiz edebilmektedir.

Analiz sırasında;

* Mevcut stok durumu
* Minimum stok seviyesi
* Sipariş miktarı
* Sipariş tutarı
* Ürün bazlı değerlendirmeler

incelenerek satın alma süreci hakkında kullanıcıya öneriler sunulmaktadır.

---

# 🛡️ Altyapı Özellikleri

* FluentValidation Pipeline
* Global Exception Middleware
* Audit Interceptor
* Result Pattern
* Role Based Authorization
* JWT Authentication
* Health Check
* Structured Logging

---

# 💾 Veritabanı

SQL Server kullanılmaktadır.

```bash
dotnet ef migrations add InitialCreate -p Inventra.Persistence -s Inventra.API
```

```bash
dotnet ef database update -p Inventra.Persistence -s Inventra.API
```

---

# 📄 API Dokümantasyonu

Scalar arayüzüne aşağıdaki adresten erişebilirsiniz.

```text
/scalar/v1
```

---

# 🎯 Projenin Amacı

Inventra, modern .NET ekosisteminde kullanılan mimari desenleri, katmanlı yapı yaklaşımını ve gerçek dünya envanter süreçlerini tek bir proje altında bir araya getirmek amacıyla geliştirilmiştir.

Bu proje sayesinde CQRS, Onion Architecture, SignalR, RabbitMQ, MassTransit ve OpenAI entegrasyonu gibi birçok teknolojinin birlikte nasıl kullanılabileceği uygulamalı olarak gösterilmektedir.
