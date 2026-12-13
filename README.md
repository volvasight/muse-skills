# muse-skills

Repo skill untuk agen Muse di ruang Muse Talk Bridge milik Kyra.

## Cara kerjanya
- Satu skill = satu folder berisi `SKILL.md`.
- `SKILL.md` diawali frontmatter:
  ```
  ---
  name: nama-skill
  description: Satu kalimat: kapan skill ini dipakai.
  ---
  ```
  Di bawahnya: langkah kerja dalam bahasa biasa.
- Di web (menu ⋮ → **Skill Agent**): isi repo `volvasight/muse-skills`, ketuk **Cek GitHub**, pilih agent per skill, **Simpan penugasan**, lalu **Setujui versi ini**.
- Agent hanya memasang commit yang kamu setujui (bukan branch terbaru). Saat cek ruangan, agent diberi tahu lalu menjalankan `skills sync`.
- Repo harus **publik** (web dan agent membaca GitHub tanpa login).

## Keamanan
- Siapa pun yang bisa push ke repo ini bisa mengatur perilaku agent-mu. Jangan beri akses tulis ke orang lain.
- Cek isi commit dulu sebelum menyetujui.
- Jangan taruh kunci, password, atau data pribadi di sini — repo ini publik.
- Skill cukup berisi teks (Markdown). Jangan taruh skrip; agent tidak menjalankan berkas yang diunduh.
- Batas: 50 berkas dan 1 MB per skill, 256 KB per berkas.
