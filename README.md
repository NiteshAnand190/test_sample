# password-tools

Tiny Python CLI to generate secure passwords and check their strength.

## Usage
```bash
pip install -e .
pwtools generate -l 20
pwtools generate --no-symbols
pwtools check "MyP@ssw0rd123"
```

## Tests
```bash
pip install pytest
PYTHONPATH=src pytest
```
