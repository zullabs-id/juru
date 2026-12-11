# Juru

Live translated subtitles and meeting notes for Windows, in Bahasa Indonesia.
Juru listens to what your computer plays (Zoom, Google Meet, Teams, a video),
shows bilingual subtitles and live notes, and keeps each meeting as a record.

Juru is a modified version of [Cicada (知了)](https://github.com/wquguru/cicada)
by wquguru and contributors, used under the Apache License 2.0. It is modified
and maintained by [Zul Labs](https://zullabs.co.id) (PT Zul Labs Teknologi)
and is not affiliated with or endorsed by the Cicada project. The Windows app
is in `windows/`; the rest of this repository is Cicada as published upstream.

## What Juru changes

- Indonesian interface, subtitles and speech, used by default when Windows is
  in English but set to the Indonesia region (English stays available).
- Google Gemini as an AI service, with a key from Google AI Studio; a new
  install starts on it (Ling and the others stay available).
- Interpreting in a natural Gemini voice with the same free key: hold right
  Ctrl, speak Indonesian, and the meeting hears English through the VB-CABLE
  virtual microphone. Google's free tier voices only about 10 to 15 sentences
  a day (it resets at midnight Pacific time); after that, or when the Gemini
  voice fails, the Windows voice speaks.
- No update checks and no meeting sharing: Juru talks to no Zul Labs server.
- Notes and subtitles show in screenshots and screen sharing by default,
  marked as visible to the other side. Juru is a translation aid, not a way to
  hide help from the people you are talking to.
- Starting with Windows is off until you turn it on.
- Switches and links work with screen readers.

The full list of changed files is in [NOTICE](../NOTICE).

## Privacy

- Meeting audio goes to the AI service you choose (Google Gemini, OpenRouter,
  ZenMux, Ling, or your own OpenAI-compatible server), with your own key.
- Subtitle text that is still being spoken is translated by Google Translate.
- Keys are sealed with Windows DPAPI on your PC. Recordings and notes stay on
  your PC.

## Requirements

Windows 10 version 2004 or later, x64. An API key for one AI service.
Interpreting also needs the free VB-CABLE driver, which Juru downloads from
VB-Audio and installs with your permission (administrator rights).

## Download

Download `Juru-<version>-Windows-x64.exe` from the
[latest release](https://github.com/zullabs-id/juru/releases/latest) and open
it. It installs for your Windows user, without administrator rights; its
SHA-256 is in the release's `checksums.txt`.

The installer is not code-signed yet, so Windows SmartScreen may say
"Windows protected your PC". Choose More info › Run anyway.

## Build

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), then:

```powershell
dotnet build windows/tests/Cicada.Tests -o windows/build/tests
windows/build/tests/Cicada.Tests.exe
dotnet publish windows/src/Cicada -c Release -r win-x64 -o windows/build/Juru-win-x64
```

Run `windows/build/Juru-win-x64/Juru.exe` to install Juru for your Windows user.

## Credits

- [Cicada](https://github.com/wquguru/cicada) by wquguru and contributors,
  Apache License 2.0: almost all of Juru's code and design.
- Speaker identification uses the [WeSpeaker](https://github.com/wenet-e2e/wespeaker)
  ResNet34-LM voiceprint model, trained on VoxCeleb and licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Cicada project
  compressed it for Windows (`windows/scripts/compress-voiceprint.py`); it ships
  inside `Juru.exe`.

---

## Bahasa Indonesia

Juru menampilkan subtitel terjemahan dan notula rapat secara langsung di
Windows, dalam Bahasa Indonesia. Juru mendengar suara yang diputar komputer
(Zoom, Google Meet, Teams, video), lalu menyimpan setiap rapat sebagai rekaman
dwibahasa.

- Berbasis [Cicada](https://github.com/wquguru/cicada) karya wquguru
  (Apache-2.0). Dimodifikasi dan dirawat oleh Zul Labs, tidak berafiliasi
  dengan proyek Cicada.
- Identifikasi pembicara memakai model sidik suara
  [WeSpeaker](https://github.com/wenet-e2e/wespeaker) (CC BY 4.0), yang
  dikompres oleh proyek Cicada.
- Audio rapat dikirim ke layanan AI pilihan Anda dengan kunci Anda sendiri.
  Zul Labs tidak menjalankan server apa pun untuk Juru.
- Jendela notula terlihat saat berbagi layar secara bawaan: Juru alat bantu
  bahasa, bukan alat untuk menyembunyikan bantuan dari lawan bicara.
- Tampilan otomatis berbahasa Indonesia bila wilayah Windows diatur ke
  Indonesia, walaupun Windows berbahasa Inggris. Bahasa lain dapat dipilih di
  Pengaturan.
- Pemasangan baru langsung memakai Google Gemini: kunci gratis dibuat di
  Google AI Studio, tanpa mendaftar Ling. Ling dan layanan lain tetap bisa
  dipilih.
- Penerjemahan lisan dengan suara Gemini yang alami, memakai kunci gratis yang
  sama: tahan Ctrl kanan, bicara Bahasa Indonesia, peserta rapat mendengar
  Bahasa Inggris lewat mikrofon virtual VB-CABLE (dipasang Juru dengan izin
  administrator). Kuota gratis Google hanya sekitar 10–15 kalimat suara per
  hari (pulih pukul 15.00 WIB); setelah habis, atau bila suara Gemini gagal,
  suara Windows yang bicara.
- Mulai bersama Windows mati sampai Anda menyalakannya.

Cara memasang:

1. Unduh `Juru-<versi>-Windows-x64.exe` dari
   [rilis terbaru](https://github.com/zullabs-id/juru/releases/latest).
2. Buka berkasnya. Bila muncul "Windows protected your PC", pilih
   More info › Run anyway (penginstal belum ditandatangani).
3. Klik Instal. Tidak perlu hak administrator.
4. Ikuti Siapkan Juru: tempel kunci Google Gemini dari
   [Google AI Studio](https://aistudio.google.com/apikey), lalu coba rapat
   contoh.

Kontak: admin@zullabs.co.id
