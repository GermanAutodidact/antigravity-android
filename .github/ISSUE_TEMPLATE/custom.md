---
name: Custom issue template
about: Security Audit Report & Automated APK Build
title: ''
labels: ''
assignees: ''

---

# Auftrag: Vollständiges Sicherheits-Audit (`AUDIT_REPORT.txt`) + automatischer APK-Build-Workflow

Erledige in diesem Repository zwei klar abgegrenzte Aufgaben, ohne die bestehende App-Funktionalität kaputt zu machen. Verändere keinen App-Quellcode außer es ist für einen sauberen CI-Build zwingend erforderlich.

---

## Aufgabe 1: Vollständiges Sicherheits- & Transparenz-Audit als `AUDIT_REPORT.txt`

Analysiere das gesamte Repository (Quellcode, Build-Skripte, AndroidManifest, Web-Frontend, native Module, Updater-Logik) und erzeuge im Root-Verzeichnis eine einzige, sauber strukturierte Textdatei namens **`AUDIT_REPORT.txt`**.

Die Datei muss so aufgebaut sein, dass sie sowohl von einem Menschen in 2 Minuten gelesen als auch direkt in ein externes LLM (z. B. Google AI Studio) für eine Zweitmeinung hochgeladen werden kann. Sie muss exakt folgende Abschnitte mit konkreten Dateipfaden und Zeilennummern enthalten:

1. **EXECUTIVE VERDICT (Kurz-Urteil):**
   - Klare Einstufung: `SAUBER`, `AUFFÄLLIG` oder `KRITISCH` mit Begründung in maximal 5 Stichpunkten.
2. **ANDROID-BERECHTIGUNGEN (`AndroidManifest.xml`):**
   - Vollständige Liste aller angeforderten Permissions (insbesondere `MANAGE_EXTERNAL_STORAGE`, `INTERNET`, `REQUEST_INSTALL_PACKAGES`, Foreground Services, Boot-Receiver) inklusive exakter Begründung, wo im Code jede Berechtigung tatsächlich genutzt wird.
   - Füge den vollständigen Inhalt der `AndroidManifest.xml` (bzw. des Manifest-Templates) wörtlich ein.
3. **NETZWERK, URLS & DATENABFLUSS:**
   - Liste **jede** im Code, in Skripten oder im Frontend vorkommende Domain, URL, IP-Adresse, API-Endpoint und Webhook auf (gruppiert in: Offizielle Google-Endpoints / GitHub-Release-Endpoints / Drittanbieter oder unbekannte Ziele).
   - Prüfe explizit auf Telemetrie, Analytics, Crash-Reporter, Remote-Code-Execution oder versteckte Weiterleitungen.
4. **OAUTH, TOKENS & PASSWÖRTER:**
   - Erkläre exakt mit Dateipfaden, wie der Google-Login funktioniert, wo OAuth-Tokens/Cookies gespeichert werden und ob jemals Credentials an andere Ziele als offizielle Google-Domains gesendet werden.
5. **VORKOMPILIERTE BINARIES & EXTERNE DOWNLOADS (BLINDE FLECKEN):**
   - Liste jede im Repo liegende Binärdatei (`.so`, ausführbare Dateien, Archive) sowie jede Datei auf, die beim Build oder zur Laufzeit aus dem Internet nachgeladen wird.
   - Gib jeweils die exakte Download-URL (bzw. den Dateipfad im Repo) und den SHA-256-Hash an, damit sofort erkennbar ist, was nicht aus lokalem Quellcode kompiliert wird.
6. **OTA-UPDATER-PRÜFUNG:**
   - Zeige exakt, von welcher URL der eingebaute Updater Updates zieht, ob Signaturen/Hashes geprüft werden und wie man die Update-URL auf diesen eigenen Fork umstellt.

---

## Aufgabe 2: Deterministischer GitHub-Actions-Workflow (`.github/workflows/build-own-apk.yml`)

Erstelle einen sofort lauffähigen GitHub-Actions-Workflow auf `ubuntu-latest`, der die APK vollständig aus dem Quellcode dieses Repositories baut:

1. **Trigger:** `workflow_dispatch` (manueller Start-Button) sowie automatisch bei Push auf den Standard-Branch.
2. **Build-Pipeline:** Nutze das vorhandene Build-System dieses Repositories (prüfe zuerst `build/` und bestehende Build-Skripte, installiere im Workflow alle nötigen Pakete/Tools wie Java/Android Build-Tools/Rust/etc., die für einen grünen Lauf fehlen).
3. **Signierung ohne manuelle Hürde:**
   - Falls die GitHub Secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` und `KEY_PASSWORD` gesetzt sind, nutze diese zum Signieren der APK.
   - Falls keine Secrets gesetzt sind, generiere im Workflow automatisch einen sauberen PKCS12-Signierschlüssel per `keytool`, damit der erste Build sofort ohne manuelle Vorbereitung durchläuft.
4. **Ausgabe:** Lade die fertig signierte `.apk` sowie ihre `.sha256`-Prüfsumme über `actions/upload-artifact@v4` hoch.
5. **Verifikation vor Abschluss:** Führe den Build-Prozess in deiner eigenen Sandbox einmal komplett bis zur fertigen `.apk` aus und prüfe, dass keine fehlenden Abhängigkeiten oder Pfadfehler auftreten, bevor du den Pull Request abschließt.
