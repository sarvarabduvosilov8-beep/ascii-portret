# Jonli ASCII portret

Brauzerda ishlaydigan, rasmni jonlantirilgan ASCII portretga aylantiruvchi sayt. Rasmni yuklang, kadrni sozlang, ko'zlarni AI yordamida aniqlang yoki qo'lda belgilang; soch maskasini tuzating, fonni ajrating, rang rejimlari va kursor/to'lqin interaksiyalarini sinang. Tayyor portretni PNG yoki brauzer qo'llaydigan MP4/WebM video qilib saqlash, musiqa yoqish yoki o'z trekini yuklash mumkin.

Sayt manzili: https://portret-asciisd.vercel.app/

## Ishga tushirish

Bu build bosqichisiz statik sayt: `index.html` ni statik hostingga joylash kifoya. Alohida server yoki API kaliti kerak emas. Rasm va audio ishlovi brauzerda bajariladi; MediaPipe JavaScript/WASM kutubxonasi birinchi AI tahlilida jsDelivr CDN'dan yuklanadi, `.task` va `.tflite` modellar esa `models/` ichida saqlanadi.

## AI va aniqlik

Face Landmarker ko'z nuqtalarini, Hair Segmenter soch maskasini qurilmada aniqlaydi. Surat uchinchi tomon AI xizmatiga yuborilmaydi. Natija surat burchagi, yorug'lik, soch turi va bosh kiyimga qarab farq qiladi; 100% aniqlik kafolatlanmaydi. Soch modelining model kartasida mIoU 81.5% ko'rsatilgan (bu har bir surat uchun aniqlik foizi emas). AI aniqlamagan joylarni “Maskni tuzatish” cho'tkasi bilan qo'lda qo'shish yoki o'chirish mumkin. AI modeli yuklanmasa, avvalgi ko'z aniqlash va geometrik soch harakati zaxira usuli ishlaydi.

## Modellar va litsenziya

- [MediaPipe Face Landmarker](https://huggingface.co/litert-community/MediaPipe-FaceLandmarker) — ko'z va yuz landmarklari.
- [MediaPipe Hair Segmenter](https://huggingface.co/litert-community/MediaPipe-ImageSegmenter-Hair) — soch maskasi.
- Modellar va MediaPipe Tasks Vision Apache License 2.0 asosida tarqatiladi; litsenziya matni `models/LICENSE-APACHE-2.0.txt` faylida.

Video yozish `MediaRecorder` va canvas capture orqali bajariladi. Brauzer qo'llasa MP4, aks holda WebM yuklanadi; audio trek yozuvga qo'shilishi brauzer imkoniyatiga bog'liq.
