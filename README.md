# Nuclei Templates — Randedet (Portal Pemerintah Daerah)

Kumpulan template untuk lab rentan kamu + beberapa generik.

## Mapping Endpoint ➜ Template
- `/sql` ➜ `webapp-sqli-sql-endpoint.yaml` (CWE-89)
- `/login` ➜ `webapp-sqli-login-error.yaml` (CWE-89)
- `/xss` ➜ `webapp-xss-reflected.yaml` (CWE-79)
- `/ssrf` ➜ `webapp-ssrf-file-scheme.yaml` (CWE-918)
- `/lfi` ➜ `webapp-lfi-etc-passwd.yaml` (CWE-22)
- `/command` ➜ `webapp-rce-command.yaml` (CWE-78)
- `/file_upload` ➜ `webapp-upload-unrestricted.yaml` (CWE-434)
- `/deserialization` ➜ `webapp-deserialization-pickle.yaml` (CWE-502)
- `/xxe` ➜ `webapp-xxe-indicator.yaml` (CWE-611)
- `/api/users` ➜ `webapp-infoleak-api-users.yaml` (CWE-200)
- `/api/debug` ➜ `webapp-infoleak-api-debug.yaml` (CWE-200)

> Catatan CVE: aplikasi custom umumnya **tidak memiliki CVE tersendiri**; yang disertakan adalah **CWE** (kelas kelemahan). Tambahan CVE referensial bisa ditaruh di field `reference` bila ingin membandingkan pola serupa pada produk lain.

## Cara pakai
```bash
nuclei -u https://targetmu.tld -t nuclei-templates-randedet/ -rl 3 -c 2 -irr -vv
```

## Tambahan generik
- `bonus-exposed-git-config.yaml` deteksi `.git/config`
- `bonus-exposed-env.yaml` deteksi `.env`
- `bonus-backup-files.yaml` deteksi file backup umum

**Disclaimer:** Gunakan hanya pada aset yang kamu miliki/berizin.
