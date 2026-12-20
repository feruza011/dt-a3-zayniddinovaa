# AMALIY MASHG‘ULOT 3. REST API VA XABAR NAVBATI ORQALI INTEGRATSIYA

**Talaba:** [Ism-familiyangiz]  
**Guruh:** [Guruhingiz]  
**Variant:** 1 (Buyurtma)  
**Sana:** 20.12.2026  

---

## 1. Resurs modeli va URI sxemasi

| Metod va URI | Vazifasi | Muvaffaqiyatli kod | Xatolik kodlari |
|---|---|---|---|
| `POST /buyurtmalar` | Yangi buyurtma yaratish | 201 | 400, 409 |
| `GET /buyurtmalar` | Buyurtmalar ro‘yxati (sahifalash) | 200 | — |
| `GET /buyurtmalar/{id}` | Bitta buyurtmani olish | 200 | 404 |
| `PATCH /buyurtmalar/{id}` | Buyurtma holatini o‘zgartirish | 200 | 400, 404, 409 |
| `DELETE /buyurtmalar/{id}` | Buyurtmani o‘chirish | 204 | 404 |

## 2. OpenAPI tavsifi

FastAPI yordamida OpenAPI 3.1.0 tavsifi avtomatik hosil qilindi (`http://localhost:8000/openapi.json` va interaktiv Swagger UI: `http://localhost:8000/docs`).

## 3. Holat kodlari jadvali

| So‘rov | Kutilgan | Olingan | Izoh |
|---|---|---|---|
| `POST /buyurtmalar` (yangi) | 201 | 201 | Yangi resurs yaratildi, `Location` sarlavhasi qaytdi |
| `GET /buyurtmalar/{id}` | 200 | 200 | Buyurtma ma’lumotlari olindi |
| `GET /buyurtmalar?sahifa=1&limit=5` | 200 | 200 | Sahifalangan ro‘yxat |
| `PATCH` (to‘g‘ri o‘tish) | 200 | 200 | `yaratildi` -> `tolandi` |
| `DELETE` (mavjud yozuv) | 204 | 204 | Muvaffaqiyatli o‘chirildi |
| `POST` (noto‘g‘ri ma’lumot) | 400 | 400 | Problem Details (`application/problem+json`) |
| `GET` (mavjud bo‘lmagan id) | 404 | 404 | Topilmadi |
| `PATCH` (noto‘g‘ri o‘tish) | 409 | 409 | Ziddiyat |

## 4. Idempotentlik tajribasi

`idempotent_sinov.sh` skripti orqali bir xil `Idempotency-Key` bilan 5 marta `POST /buyurtmalar` so‘rovi yuborildi:

| So‘rov | HTTP kodi | Natija |
|---|---|---|
| 1 | 201 Created | Yangi yozuv yaratildi |
| 2 | 200 OK | Avvalgi natija qaytarildi |
| 3 | 200 OK | Avvalgi natija qaytarildi |
| 4 | 200 OK | Avvalgi natija qaytarildi |
| 5 | 200 OK | Avvalgi natija qaytarildi |

**Bazadagi yozuvlar:** avval = `5`, keyin = `6`, yangi yozuv = `1`.  
**Tahlil:** Haqiqiy tizimlarda idempotentlik kalitlari barcha servis nusxalari ko‘ra oladigan umumiy omborda (masalan, Redis) amal qilish muddati (odatda 24 soat) bilan saqlanishi kerak.

## 5. Broker konfiguratsiyasi (RabbitMQ)

| Element | Nomi | Turi / parametri |
|---|---|---|
| Almashtirgich | `hodisalar` | `topic`, `durable=True` |
| 1-navbat | `tolov` | `durable=True`, `x-dead-letter-exchange = dlx` |
| 2-navbat | `bildirishnoma` | `durable=True`, `x-dead-letter-exchange = dlx` |
| Bog‘lanish kaliti | `buyurtma.*` | topic routing key |
| DLQ | `dlq` | `durable=True` (`dlx` fanout almashtirgichiga bog‘langan) |

## 6. Navbat uzunligi (`natijalar/navbat.csv`)

`tolov` va `bildirishnoma` iste’molchilari to‘xtatilib, `yubor.py 200` orqali 200 ta so‘rov yuborildi (`xato: 0`, `p50=51.1 ms`, `p95=56.8 ms`, `jami=10.24 s`).

| Holat | Natija |
|---|---|
| Iste’molchilar o‘chiq | 200 ta xabar navbatda to‘plandi, hech biri yo‘qolmadi |
| Iste’molchilar qayta yoqildi | Xabarlar ketma-ket qayta ishlanib, navbat `0` ga tushdi |
| 41.7 – 61.5 s | `tolov`: 0, `bildirishnoma`: 0, `dlq`: 4 |

**Tahlil:** Xabarlar `durable=True` navbat va `delivery_mode=2` (diskka yozish) tufayli yo‘qolmadi. Navbatning bo‘shash tezligi iste’molchining bitta xabarni qayta ishlash vaqtiga va iste’molchi nusxalari soniga bog‘liq.

## 7. Deduplikatsiya va DLQ

`py buzuq_yubor.py` orqali 2 ta buzuq xabar yuborildi (1 ta sintaktik buzuq JSON va 1 ta mantiqan buzuq ma’lumot).  
Natijada `py navbat_kuzat.py --bir-marta --aniq` buyrug‘ida `dlq` navbatida **4 ta xabar** paydo bo‘ldi (2 ta xabar × 2 ta iste’molchi: `tolov` va `bildirishnoma`).

**Tahlil:** Buzuq (poison) xabarni qayta navbatga qo‘yish (`requeue=True`) foydasiz, chunki u yana xato berib, cheksiz aylanish hosil qiladi va navbatni bloklab qo‘yadi.

## 8. Broker o‘chgan holat (dual-write muammosi)

Broker to‘xtatilgan paytda `POST /buyurtmalar` so‘rovi `503 Service Unavailable` qaytaradi, ammo yozuv API xotirasida/bazasida saqlanib qoladi. Natijada mijoz so‘rov amalga oshmadi deb o‘ylaydi, bazada esa yozuv bor, hodisa esa yuborilmagan bo‘ladi.  
**Yechim:** Outbox naqshi — ma’lumot va hodisa bitta tranzaksiya ichida bazaga (outbox jadvaliga) yoziladi, alohida jarayon esa uni brokerga uzatadi.

## 9. Xulosa

* **Sinxron (REST)** aloqa foydalanuvchi darhol javob kutadigan operatsiyalarda (ma’lumotni o‘qish, autentifikatsiya) tanlanadi.
* **Asinxron (xabar navbati)** aloqa uzoq davom etadigan, bir nechta xizmatga xabar berilishi kerak bo‘lgan (pub/sub) yoki vaqtinchalik uzilishlarga chidamli jarayonlarda qo‘llaniladi.
* **At-least-once** xabar yo‘qolmasligini kafolatlaydi, lekin takrorlanmasligini kafolatlamaydi; shuning uchun iste’molchi tomonida **deduplikatsiya** zarur.
