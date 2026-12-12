# Bug Bounty

Dibuat oleh Hashirama | $enju

Panduan memilih program bug bounty resmi, memeriksa scope, menghindari duplikat, menguji satu hipotesis secara aman, memvalidasi dampak, dan menulis laporan.

## Isi paket

- `SKILL.md`
- `skill.yaml`
- `README.md`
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

Paket ini adalah panduan kerja untuk agen AI. Paket ini tidak memasang dirinya sendiri, tidak membawa kredensial, dan tidak memberi izin untuk mengubah data live, membelanjakan biaya, atau mengirim trafik pengujian tanpa persetujuan user.
