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

## Folder depth test
Each file has a different old package, to test how many folders deep a scanner reads.

| Folders deep | package-lock.json | requirements.txt |
|---|---|---|
| 0 | lodash 4.17.20 | urllib3 1.26.4 |
| 1 (level1) | minimist 1.2.5 | Jinja2 2.11.2 |
| 2 (level1/level2) | ini 1.3.5 | PyYAML 5.3.1 |
| 3 (level1/level2/level3) | node-forge 0.10.0 | requests 2.19.1 |
