# Scanner file name test
Do not install these packages. The old versions are here on purpose, to test which package files a scanner reads.

| File | Package | What it tests |
|---|---|---|
| requirements.txt | urllib3 1.26.4 | Normal file, exact version |
| requirements.txt | certifi | No version |
| requirements.txt | Werkzeug >=3.0.0,<3.0.3 | Version range |
| requirements-docs.txt | pillow 10.2.0 | Different file name |
| requirements-tests.txt | PyJWT 2.8.0 | Different file name |
| requirements_dev.txt | PyMySQL 1.1.0 | Different file name |
