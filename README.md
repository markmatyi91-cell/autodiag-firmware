# autodiag-firmware

Aláírt firmware-frissítések a saját AutóDiag OBD-eszközhöz.

- `manifest.json` – a legújabb verzió, a fájl SHA-256 ellenőrzőösszege és ECDSA P-256 aláírása.
- `firmware-<verzió>.bin` – a lefordított firmware.

Az eszköz csak akkor telepít, ha az aláírás a beépített nyilvános kulccsal ellenőrizhető,
így a tároló tartalmát más nem tudja az eszközre juttatni.
