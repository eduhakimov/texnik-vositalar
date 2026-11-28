# texnik-vositalar — sifat nazorati (QA) jurnali

Topilmalar agentlar tomonidan aniqlanib, qo‘lda tekshirilib tuzatildi. Manba: `darslar/*.html`.

## 2026-11-28 · texnik-vositalar_m1.jsonl
- m05 · med · fakt · TUZATILDI: Question has no reference point: 4560 b. is ~76x the purchase price (60 b.) but only ~17x the tank printer and ~3x the laser; marked answer 'bir necha o‘n baravar' is ambiguous without 'xarid narxidan
- m03 · low · til · TUZATILDI: Garbled, illogical sentence (says an external-case server has no processor); intended meaning is that location does not make a CPU peripheral.
- m06 · low · boshqa · TUZATILDI: Mascot says 'first box' in lesson 6, contradicting lessons 1-5 where boxes were already opened.
- m06 · low · vidjet · TUZATILDI: Video-lesson scenario requires the webcam specifically; a plausible correct choice (Videokamera/ko‘zgusiz kamera) is reported as 'Yetishmaydi: Veb-kamera'.
- m06 · low · vidjet · TUZATILDI: Stream scenario rejects a camcorder/mirrorless camera as the face camera; accept either webcam or camera.
- m05 · low · vidjet · TUZATILDI: For 48-bit colour the reduction to 8-bit is 6x, not 3x; message is wrong for that option.
- a06 · vidjet · TUZATILDI: printer o‘rnatish oynasi 390 px da 5 px toshardi — min-width:0 va so‘z bo‘linishi qo‘shildi.

## 2026-11-28 · texnik-vositalar_m2.jsonl
- m11 · low · til · TUZATILDI: Typo: 'dasturisiz' is not a valid Uzbek form; should be 'dastursiz' (glossary entry WebRTC).
- m11 · med · fakt · TUZATILDI: 1920x1080x30 fps x 24 bit is about 1.5 Gbit/s, not 'hundreds of megabits'; the stated figure understates it by an order of magnitude.
- m13 · low · til · TUZATILDI: Ungrammatical: accusative 'Proyektorni' with 'havo chiqishini' makes the phrase ungrammatical/ambiguous (it is the vents that get blocked).
- m14 · low · fakt · TUZATILDI: Iris recognition uses the iris (kamalak parda), not the pupil (qorachiq); biometric example is technically wrong.

## 2026-11-28 · texnik-vositalar_a1.jsonl
- a02 · med · fakt · TUZATILDI: Trial title says 11,9 GB but the task text below gives Display Memory 8,1 GB (128 MB dedicated + 7,9 GB shared); the 11,9 GB figure belongs to the discrete-GPU mock-up, so title contradicts its own ta
- a02 · low · fakt · TUZATILDI: Display Memory is defined in the lesson as dedicated + shared; 128 MB + 7,9 GB = about 8,0 GB, not 8,1.
- a02 · low · boshqa · TUZATILDI: Wrong cross-reference: a17 (drivers) and a18 (diagnostics) contain no BIOS/UEFI content at all, so students are sent to lessons that do not cover it.
- a02 · fakt · ESLATMA (o‘zgartirilmadi): dxdiag labels mismatch real Windows GUI: in the dxdiag window (Display tab) the fields are 'Approx. Total Memory', 'Display Memory (VRAM)' (= dedicated only) and 'Shared Memory'; 'Dedicated Memory' an
- a05 · fakt · ESLATMA (o‘zgartirilmadi): w-py task 4 (webcam stream vs USB 2.0): uncompressed 1280x720@30 fps YUY2 = 442,4 Mbit/s is labelled 'USB 2.0: siqilmagan holda sig‘adi' because the threshold is the nominal 480 Mbit/s. Real USB 2.0 p
- a06 · low · til · TUZATILDI: Invisible soft hyphen (U+00AD) inside the word 'boshdan' in the scenario 2 text of the queue simulator; can break copy/search and renders oddly.
- a07 · low · fakt · TUZATILDI: Boss document 5 is expected to use profile A (ADF), but a bound journal cannot be fed through an ADF; document 2 explicitly says 'bog‘lanmagan varaqlar' for this reason, so document 5 is inconsistent 
- a03 · boshqa · RAD ETILDI: Menu naming inconsistent across the course: a08, a10, a11, a12, a14 and the Control Panel path in a09 use 'Tovush' for Sound (matching Windows Uzbek UI, 'Uskuna — Windows’da rasmiy o‘zbekcha interfeys yo‘q; «Ovoz»/«Tovush» ikkalasi tushunarli, inglizcha nom qavsda bor
- a05 · boshqa · RAD ETILDI: Menu naming inconsistent: a10 (and a03) use 'Tizim → Tovush → Kirish' for the Input page, a05 uses 'Ovoz → Kiritish' in about 10 places (steps, w-match, quiz, q — Windows’da rasmiy o‘zbekcha interfeys yo‘q; «Ovoz»/«Tovush» ikkalasi tushunarli, inglizcha nom qavsda bor

## 2026-11-28 · texnik-vositalar_a2.jsonl
- a16 · med · fakt · TUZATILDI: Marked-correct option is technically wrong: Windows Explorer exposes only the iPhone camera roll (DCIM) over USB, not Files-app PDFs (the lesson itself says Internal Storage → DCIM). The option wordin
- a16 · med · fakt · TUZATILDI: Explanation must match the corrected answer of the iPhone/PDF boss question (cable shows only DCIM photos/videos).
- a16 · low · vidjet · TUZATILDI: Text says 'more than 9' but the simulator passes at best>=9 (and heading says 9+); contradictory wording.
- a12 · low · vidjet · TUZATILDI: Rehearsal timer code uses total tolerance 10% in normal mode and 3% only in Boss mode; text implies 3% for both.
- a19 · low · til · TUZATILDI: Untranslated Russian gloss in Cyrillic inside Uzbek Latin text; replace with the English term used elsewhere in the course.
