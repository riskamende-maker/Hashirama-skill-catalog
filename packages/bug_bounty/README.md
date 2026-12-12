# Bug Bounty

Dibuat oleh Hashirama | $enju

Panduan memilih program bug bounty resmi, memeriksa scope, menghindari duplikat, menguji satu hipotesis secara aman, memvalidasi dampak, dan menulis laporan.

## Isi paket

- `SKILL.md`
- `skill.yaml`
- `README.md`
- `LICENSE`
- `THIRD-PARTY-NOTICES.md`
- `references/SOURCE.md`
- `references/checklist.md`
- `references/code-audit.md`
- `references/findings-tracker.md`
- `references/hypothesis-and-impact.md`
- `references/master-workflow.md`
- `references/program-intake.md`
- `references/program-selection.md`
- `references/report-template.md`
- `references/report-writing.md`
- `references/tools.md`

## Kebutuhan

Tidak wajib API key untuk memasang skill. Program tertentu dapat membutuhkan akun tes, data tes, atau KYC sesuai aturan program.

## Batas keamanan

- Hanya aset in-scope pada program resmi.
- Wajib persetujuan user sebelum menjalankan tool atau mengirim trafik pengujian.
- Kredensial tidak boleh masuk command line, environment, log, chat, atau laporan.
- Bukti seminimal mungkin dan teredaksi; tanpa DoS, phishing, spam, atau tindakan destruktif.
- Laporan tidak boleh disubmit sebelum user meninjau dan menyetujui laporan persisnya.
- Atribusi sumber pihak ketiga dipertahankan di `references/SOURCE.md`.

## Lisensi

Paket ini dilisensikan di bawah **Lisensi Skill Hashirama | $enju v1.0** (`Hashirama-Skill-1.0`); lihat `LICENSE`. Lisensi custom ini mengizinkan instalasi dan penggunaan sendiri/internal, termasuk memakai hasil kerja berbayar yang dibuat dengan bantuan skill, tetapi melarang menjual, membagikan ulang, mengunggah ulang, mirror, memberi sublicense, atau mendistribusikan skill/bagian substansialnya tanpa izin tertulis Hashirama | $enju. Kredit, copyright, dan teks lisensi wajib dipertahankan.

Lisensi custom tersebut hanya membatasi materi original/adaptasi sejauh haknya dimiliki oleh Hashirama | $enju. Materi upstream tetap tunduk pada copyright dan lisensi MIT upstream yang dicantumkan di `THIRD-PARTY-NOTICES.md` dan `references/SOURCE.md`; atribusi tersebut wajib dipertahankan.

Perubahan lisensi ini berlaku untuk versi 1.1.0 dan salinan yang diperoleh setelah perubahan. Salinan versi 1.0.1 yang sudah diperoleh secara sah di bawah MIT License tetap mengikuti MIT License untuk salinan tersebut.

Paket ini adalah panduan kerja untuk agen AI. Paket ini tidak memasang dirinya sendiri, tidak membawa kredensial, dan tidak memberi izin untuk mengubah data live, membelanjakan biaya, atau mengirim trafik pengujian tanpa persetujuan user.
