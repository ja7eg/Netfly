# Netfly — experimental browser camera page (privacy notice)

This repository contains an HTML page, JavaScript configuration, and an image asset. It is an experimental prototype, not a general-purpose or production-ready camera application.

## Privacy notice

The current source presents an image-themed page with a generic viewing button. Under certain conditions it requests access to a front-facing camera, captures a still image without showing a preview, and sends that image together with a user identifier to an external backend before redirecting.

The interface does not clearly explain this data transfer before the camera request. The repository does not establish who receives the images, how long they are retained, or how someone can withdraw consent. A browser permission prompt is not a substitute for informed consent to transmit a photograph.

**Do not deploy or use this version to collect other people's images.** It needs explicit, informed consent, a visible camera preview, a separate user-controlled capture and upload confirmation, documented destination and retention settings, and a way to cancel or delete data before it is suitable for a consent-based application.

The source is retained for review. No verified safe deployment or supported public service is claimed.

## Repository structure

- `index.html` — the current browser interface and associated JavaScript.
- `config.js` — configuration file.
- `porsche.png` — image asset.

## O‘zbekcha

Bu brauzer kamerasi sahifasining tajriba nusxasi. Hozirgi interfeys tashqi serverga rasm yuborilishini avvaldan aniq tushuntirmaydi. Boshqalarning suratlarini ularning ongli va aniq roziligisiz yig‘mang. Ommaviy ishlatishdan oldin ko‘rinadigan kamera preview, alohida suratga olish va yuborish tasdig‘i hamda ma’lumotlarni saqlash va o‘chirish qoidalari kerak.
