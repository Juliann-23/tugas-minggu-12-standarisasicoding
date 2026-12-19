# Latihan Automasi & CI/CD

Project ini dibuat untuk tugas mata kuliah Standarisasi Coding (Pertemuan 12) tentang penerapan pre-commit hook, linting, formatting, dan pipeline CI di GitHub Actions.

## Cara Menjalankan Lint & Test Secara Lokal
```bash
# Aktifkan virtual environment
venv\Scripts\activate

# Jalankan linter dan format check
ruff check .
black --check .

# Jalankan unit test beserta coverage gate (>= 80%)
pytest --cov=. --cov-fail-under=80
```

## Ringkasan Pipeline CI
Workflow `.github/workflows/ci.yml` berjalan otomatis setiap kali ada `push` atau `pull_request` ke branch `main`. Tahapan yang dijalankan:
1. Checkout repository dan setup Python 3.11
2. Install dependency dari `requirements.txt`
3. Cek kualitas kode dengan `ruff check .`
4. Cek kerapian format kode dengan `black --check .`
5. Jalankan unit test dengan `pytest` dan pastikan coverage minimal **80%**

## Author
- **Nama:**
- **NIM:** E41252596
