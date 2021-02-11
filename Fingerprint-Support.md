# Tested [integrated] Fingerprint Readers

| Type | USB ID | Device Name (lsusb) | Reader Name | Libfprint | Fprintd | Notes |
|------|--------|---------------------|-------------|-----------|---------|-------|
| USB internal | 08ff:2580 | Fingerprint Sensor | Authentec AES2501 | 2 (1.90.9) | 2 (1.90.1| no issues |
| USB internal | 0483:2016 | | UPEK/Thomson | 1 (0.8.3) | 1 (0.9.0) | using newer fprint software version causes reader to not verify prints. Only enrolls |