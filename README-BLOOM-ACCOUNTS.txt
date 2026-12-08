FAIRY FROGS – BLOOMING HEART V3 | Persönliche Website-Konten

Diese Version ersetzt V1/V2 des Blooming Heart. Kein Discord-Login,
kein Bot-Token, keine OAuth-Konfiguration und keine persönlichen Zugangscodes.
Die bestehende Website (einschließlich der gemeinsamen Passwörter für die
anderen, bereits geschützten Inhalte) bleibt erhalten.

1. SUPABASE > SQL EDITOR
SUPABASE-BLOOM-ACCOUNTS.sql komplett ausführen. Die Migration erstellt vier
neue Tabellen und vier serverseitige Funktionen; vorhandene Tabellen bleiben
unverändert. Passwörter werden mit bcrypt (pgcrypto) gehasht, nicht im Klartext
in der Datenbank gespeichert. Fehlversuche werden begrenzt. Die neuen Tabellen
und SQL-Funktionen sind nur für die serverseitige service_role zugänglich.

2. SUPABASE > EDGE FUNCTIONS
Neue Funktion exakt bloom-heart-accounts nennen. Inhalt von
SUPABASE-FUNCTION-bloom-heart-accounts.ts als index.ts deployen. Für diese neue
Funktion die Legacy-Einstellung Verify JWT deaktivieren, falls eingeschaltet.
Sie prüft eigene zufällige Mitgliedssitzungstoken und die bestehende, signierte
Leitungssitzung serverseitig. SUPABASE_URL und SUPABASE_SERVICE_ROLE_KEY werden
von Supabase bereitgestellt. LEITUNG_SESSION_SECRET muss derselbe bereits
vorhandene Secret-Wert sein, den leitung-zugang verwendet. Nicht ändern,
nicht in GitHub eintragen, nicht in den Chat kopieren.
FF_BLOOM_ORIGIN muss der tatsächliche Website-Origin sein (ohne Pfad oder
Endslash), Standard ist wie bei der bestehenden Leitungsfunktion
https://lvzard.github.io. Bestehende leitung-zugang NICHT überschreiben.

3. GITHUB
Nur die sechs Webdateien in das bisherige Website-Verzeichnis hochladen:
mitglieder.html, leitungszentrale.html, my-bloom.html, bloom-management.html,
bloom-heart.css, bloom-heart.js. Gleichnamige Dateien ersetzen.
SQL, TypeScript und Anleitung gehören nicht in das öffentliche Repository.
Nach erfolgreichem V3-Test die alten Bloom-Funktionen bloom-heart und
bloom-heart-discord, sofern installiert, deaktivieren/entfernen, damit alte
Zugangswege nicht weiter bestehen. Keine Tabellen löschen. Alte Testdaten werden
nicht automatisch übernommen, da es keine sichere Zuordnung zu den neuen
Konten gibt. Keine bestehenden anderen Website-Funktionen entfernen.

4. MITGLIEDER
Im bestehenden Mitgliederbereich mit Clubpasswort anmelden, dann auf die neue
Kachel Your Blooming Heart klicken. Konto erstellen: SSO-Name, Spitzname,
eigenes Website-Passwort zweimal eingeben. Nicht das Star-Stable-Passwort!
Passwort mindestens 10 Zeichen, höchstens 72 UTF-8-Bytes. Der SSO-Name ist der
Login (Groß-/Kleinschreibung egal), der Spitzname dient der Begrüßung.
Konto wartet auf Freigabe. Registrierung ist technisch auch über einen direkten
Aufruf der Unterseite möglich, gewährt aber ohne Freigabe keinerlei Zugriff
auf Aktivitätsdaten. Freigabe erst nach persönlicher Identitätsprüfung durch
die Clubleitung. SSO-Namen allein beweisen nicht die Identität.
Nach Freigabe einloggen. Nur eigene Karte/Monate sind abrufbar. Passwörter
können im eigenen Konto geändert werden; die Sitzung läuft nach 12 Stunden ab.

5. LEITUNG
Wie bisher mit dem gemeinsamen Leitungspasswort anmelden; Bloom Management
öffnen. Kein zusätzliches Leitungs-Konto erforderlich. Neue Konten erscheinen
unter Mitgliederkonten. Identität überprüfen, dann Freigeben. Die freigegebenen
Konten stehen automatisch im Auswahlfeld für Aktivitäten. Konto sperren, wenn
jemand den Club verlässt. Bei vergessenem Passwort Identität prüfen, Passwort
zurücksetzen, neues vorläufiges Passwort privat übermitteln; Mitglied soll
es unmittelbar ändern. Kein E-Mail-Versand oder automatischer E-Mail-Reset.
Sieben Kategorien, Häkchen pro Monatsabschnitt (Tage 1–7, 8–14 usw. bis zum
Monatsende), vier manuelle Heartbeat-Status, Veröffentlichung und Archivierung
wie in V2. Speichern nicht vergessen. Bei mehreren Leitungen gilt: letzte
Speicherung gewinnt.

6. LIVE-TEST MIT TESTKONTEN
Registrieren, vor Freigabe Login abweisen, Leitung freigeben, anmelden, Häkchen
und Status speichern, Karte kontrollieren. Zweites Konto anlegen und prüfen,
dass dessen Karte keine Daten des ersten anzeigt und Bloom Management nicht
aufrufbar ist. Sperrung, Abmeldung, Passwortwechsel und Monatswechsel testen.

PRÜFSTAND: JavaScript-Syntax, TypeScript-Transpilierung und HTML-Verknüpfungen
geprüft. Ein automatisierter Browserlauf wurde von der Testumgebung blockiert.
SQL-Migration, Edge Function, Anmeldung und Zugriffsschutz noch nicht live
in Supabase/GitHub getestet. Vor produktiver Nutzung Live-Test durchführen.
