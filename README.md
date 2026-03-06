# 🎓 Student Grade & Club Management System (EF & LINQ)

Bu proje, bir eğitim kurumundaki öğrencilerin **kulüp üyeliklerini, ders kayıtlarını ve sınav notlarını yönetmek** amacıyla geliştirilmiş bir **Windows Forms** uygulamasıdır.

Projenin temel amacı **Entity Framework**, **LINQ**, **Lambda Expressions** ve **SQL Server veritabanı nesneleri** (Stored Procedures, Functions, Transactions) kullanımını gerçek bir senaryo üzerinden göstermektir.

---

# 🚀 Project Purpose

Bu proje, modern ORM yaklaşımı kullanarak veritabanı işlemlerini yönetmeyi hedefler.

- Veri işlemleri **Entity Framework** ile gerçekleştirilir.
- Veri sorguları **LINQ ve Lambda Expressions** kullanılarak yazılmıştır.
- Karmaşık veritabanı işlemleri için **Stored Procedures ve Table-Valued Functions** kullanılmıştır.

Klasik **ADO.NET yaklaşımı yerine ORM tabanlı modern veri erişimi** tercih edilmiştir.

---

# 🛠 Tech Stack

| Teknoloji | Açıklama |
|-----------|----------|
| C# | Ana programlama dili |
| .NET Framework / .NET Core | Windows Forms uygulama platformu |
| Entity Framework | ORM (Database First yaklaşımı) |
| LINQ | Veri sorgulama |
| MS SQL Server | Veritabanı |
| Stored Procedures | Veritabanı işlemleri |

---

# 📋 Database Schema

Proje 4 ana tablodan oluşmaktadır:

### 👨‍🎓 TBLOGRENCI
Öğrenci bilgileri ve kulüp ilişkisini içerir.

### 📝 TBLNOTLAR
Sınav notları, ortalamalar ve başarı durumlarını tutar.

### 📚 TBLDERSLER
Eğitim verilen derslerin listesi.

### 🏫 TBLKULUPLER
Öğrencilerin katılabileceği kulüpler.

---

# ✨ Features

## 🔎 Advanced LINQ Queries

Projede çeşitli LINQ sorguları kullanılmıştır:

- **Filtreleme:** `Where()`
- **Arama:** `Contains`, `StartsWith`, `EndsWith`
- **Sıralama:** `OrderBy`, `OrderByDescending`
- **Projeksiyon:** `Select()` ve **Anonymous Types**

Bu sayede sadece gerekli veriler veritabanından çekilir.

---

## 🔗 Relational Data Management

### Navigation Properties
Entity Framework kullanılarak tablolar arası ilişkilere **navigation properties** üzerinden erişilmiştir.

Bu sayede manuel `JOIN` işlemlerine gerek kalmadan ilişkili veriler okunabilir.

### Dynamic UI Binding

ComboBox kontrolleri veritabanı tablolarına bağlanmıştır.

Kullanılan özellikler:

- `DisplayMember`
- `ValueMember`
- `DataSource`

---

## 🗄 Database Objects

### Stored Procedures

Performans ve veri kontrolü için çeşitli Stored Procedure'ler kullanılmıştır.

Örnek kullanım alanları:

- Not ekleme işlemleri
- Detaylı rapor sorguları
- Toplu veri silme işlemleri

### Table-Valued Functions

Ders bazlı not listeleri ve başarı oranları için **TVF (Table Valued Functions)** kullanılmıştır.

---

## 🔐 Transaction Management

Birden fazla tabloyu etkileyen işlemlerde veri bütünlüğünü korumak için **Transaction yönetimi** uygulanmıştır.

Örneğin:

Bir öğrenci silindiğinde:

- Öğrencinin notları silinir
- Kulüp öğrenci sayısı güncellenir

Bu işlemler **TransactionScope** ile güvenli şekilde gerçekleştirilir.

---

# 📂 Project Structure

StudentManagementSystem
│
├── Forms
│ ├── FrmStudents.cs
│ ├── FrmClubs.cs
│ └── FrmGrades.cs
│
├── Models
│ └── Entity Framework Models
│
├── Database
│ └── SQL Scripts
│
└── App.config


---

# 🚦 Installation

### 1️⃣ Veritabanını oluşturun

`dbSinavOgrenci.sql` scriptini **SQL Server** üzerinde çalıştırın.

### 2️⃣ Connection String ayarlayın

`App.config` dosyasındaki connection string'i kendi SQL Server ortamınıza göre düzenleyin.

### 3️⃣ Projeyi çalıştırın

Visual Studio ile projeyi açıp:

Build → Run


---

# 📝 Notes

Bu projede tüm veri sorguları **LINQ ve Lambda Expressions** kullanılarak yazılmıştır.

Örnek kullanım:

```csharp
var students = db.TBLOGRENCI
                 .Where(x => x.AD.Contains("Ahmet"))
                 .OrderBy(x => x.AD)
                 .Select(x => new
                 {
                     x.AD,
                     x.SOYAD
                 })
                 .ToList();
