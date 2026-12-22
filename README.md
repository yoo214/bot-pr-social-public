# Upload GitHub + Enkripsi + Voucher

## Kebenaran penting
Python di HP orang tidak bisa 100% dienkripsi. Tujuan kita: code tidak
kelihatan di GitHub, susah dibaca balik, dan bot hanya jalan kalau voucher
aktif. Kombinasinya: repo PRIVATE + compile Cython (.so) + voucher online.

## Struktur repo
- Repo GitHub: PRIVATE (Settings > Danger Zone > Change visibility)
- Yang di-upload ke Release buat pembeli: bot hasil compile (.so) +
  launcher kecil + README. JANGAN upload bot.py asli ke repo public.
- .gitignore wajib: pr_token_*.txt, session_*.json, .env, *.db

## Compile di Termux (sembunyikan code)
```bash
pkg install python clang
pip install cython setuptools
cat > setup.py <<'PY'
from setuptools import setup
from Cython.Build import cythonize
setup(ext_modules=cythonize("bot.py", language_level=3))
PY
python setup.py build_ext --inplace
```
Hasilnya file `bot.cpython-*.so`. Itu yang dibagikan, bukan bot.py.
Launcher pembeli cukup:
```python
import bot
bot.main()
```
Catatan: .so terikat versi Python + arsitektur HP. Compile di Termux
dengan versi Python yang sama seperti pembeli.

## Voucher
- Server voucher: Cloudflare Workers + D1 (gratis, tanpa VPS) atau VPS.
- Admin buat voucher lewat bot Telegram: /buat 7 (hari) -> kode voucher.
- Pembeli masukkan kode di script. Script cek ke server tiap mulai +
  tiap 1 jam: kode aktif? perangkat cocok? belum kedaluwarsa?
- Voucher diikat 1 perangkat (device id), biar tidak dibagi-bagi.
- Kalau habis/salah: script berhenti, tampilkan "Voucher habis".

File `voucher.py` di paket ini contoh cek voucher dari script.
Ganti SERVER_URL dengan alamat server voucher kamu.
Jangan taruh token bot Telegram / secret server di code pembeli.
