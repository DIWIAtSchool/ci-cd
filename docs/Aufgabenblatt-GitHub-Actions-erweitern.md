# Aufgabenblatt: GitHub Actions erweitern – Smoke-Test, Release & Discord

## Ausgangslage und Ziel

Deine Weather-API wird bei jedem Push auf `main` automatisch nach Azure deployt. In dieser Übung erweiterst du den Workflow um drei Bausteine aus dem [GitHub-Actions-Marketplace](https://github.com/marketplace?type=actions). Alle drei sind kostenlos und brauchen kein zusätzliches Azure-Angebot.

| Baustein | Was er macht | Wann er läuft |
| --- | --- | --- |
| Smoke-Test | Ruft nach dem Deployment `/WeatherForecast` auf und prüft, ob die API antwortet | bei jedem Deployment |
| GitHub-Release | Erstellt eine Release mit deiner App als ZIP-Datei | nur wenn du ein Tag wie `v1.0.0` pushst |
| Discord-Nachricht | Meldet Erfolg oder Fehler des Workflows in einem Discord-Kanal | immer am Ende, auch bei Fehlern |

Das lernst du dabei:

- eine passende Action im Marketplace finden und ihre Dokumentation (README) lesen
- Eingaben (`with:`), Ausgaben (`steps.<id>.outputs`) und Secrets einer Action verwenden
- Jobs mit `needs:` und `if:` steuern
- Berechtigungen (`permissions:`) gezielt vergeben

Arbeite im bestehenden Workflow `.github/workflows/azure-webapps-dotnet-core.yml`. Committe nach jeder Aufgabe und kontrolliere den Lauf im Tab **Actions**.

## Vorbereitung: Discord-Webhook und GitHub-Secret

Für Aufgabe 3 brauchst du eine Webhook-URL. Über diese Adresse darf GitHub Nachrichten in einen Discord-Kanal schreiben. Einen Webhook anlegen kannst du nur auf einem Server, auf dem du das Recht „Webhooks verwalten“ hast. Auf fremden Servern fehlt es meistens. Am einfachsten legst du dir deshalb einen eigenen, kostenlosen Testserver an.

Verwende dafür die Discord-Desktop-App oder den Browser ([discord.com/app](https://discord.com/app)). In der Handy-App sind die Menüs anders angeordnet.

**Schritt 1: Eigenen Testserver anlegen** (überspringen, wenn du schon einen eigenen Server hast)

1. Links in der Serverleiste ganz unten auf **+** („Server hinzufügen“) klicken.
2. **Eigenen erstellen** → **Für mich und meine Freunde** wählen.
3. Einen Namen vergeben, z. B. „CI-Test“, und auf **Erstellen** klicken.

**Schritt 2: Webhook im Kanal anlegen**

1. Mit der Maus über den Textkanal fahren, z. B. **#allgemein** (englisch: **#general**).
2. Auf das **Zahnrad** neben dem Kanalnamen klicken („Kanal bearbeiten“).
3. Links **Integrationen** wählen.
4. Auf **Webhook erstellen** klicken. Gibt es schon Webhooks, heißt es **Webhooks anzeigen** → **Neuer Webhook**.
5. Den neuen Webhook anklicken und ihm einen Namen geben, z. B. „GitHub Actions“. Bei Bedarf kannst du auch ein Bild hochladen.
6. Auf **Webhook-URL kopieren** klicken.

Die URL sieht ungefähr so aus: `https://discord.com/api/webhooks/1234567890/AbCdEf...`

**Schritt 3 (optional): Webhook testen**

Prüfe in PowerShell, ob die URL funktioniert. Ersetze dafür `HIER_DIE_WEBHOOK_URL` durch deine URL:

```powershell
Invoke-RestMethod -Method Post -Uri "HIER_DIE_WEBHOOK_URL" -ContentType "application/json" -Body '{"content":"Test von PowerShell"}'
```

Erscheint die Nachricht in deinem Kanal, ist alles richtig.

**Schritt 4: URL als Secret in GitHub speichern**

1. In deinem Repository auf GitHub: **Settings** → links **Secrets and variables** → **Actions**.
2. **New repository secret** klicken.
3. Name: `DISCORD_WEBHOOK`. Der Name muss genau so geschrieben sein wie später im Workflow. Wert: die kopierte URL.
4. **Add secret** klicken.

Im Workflow greifst du dann mit `${{ secrets.DISCORD_WEBHOOK }}` darauf zu.

Achtung: Wer die Webhook-URL kennt, kann in deinen Kanal schreiben. Sie gehört deshalb nie in die YAML-Datei oder in einen Commit, sondern immer in ein Secret. Wenn sie doch einmal öffentlich wird, lösche den Webhook in Discord und lege einen neuen an.

## Aufgabe 1: Smoke-Test nach dem Deployment

Ein grünes Deployment heißt nur, dass die Dateien in Azure angekommen sind. Ein Smoke-Test prüft, ob die API danach auch wirklich antwortet.

1. Suche im Marketplace nach **url health check** und öffne die Action **URL Health Check** von *jtalk*.
2. Lies das README. Notiere die Eingaben für die URL, die Anzahl der Versuche und die Wartezeit zwischen den Versuchen. Notiere auch die aktuelle Versionsnummer.
3. Füge im Job `deploy` nach dem Schritt „Deploy to Azure Web App“ einen neuen Schritt ein:

```yaml
      - name: Smoke-Test der API
        uses: ____________________
        with:
          url: ____________________
          max-attempts: 5
          retry-delay: 20s
```

4. Die URL schreibst du nicht von Hand hin. Der Deploy-Schritt hat die `id: deploy-to-webapp` und liefert die Adresse deiner App als Ausgabe `webapp-url`. Hänge den Pfad `/WeatherForecast` an.
5. Committe und kontrolliere im Log, ob der Smoke-Test grün ist.
6. **Experiment:** Ersetze den Pfad durch `/WeatherForecastXYZ` und committe. Was passiert mit dem Workflow? Stelle danach den richtigen Pfad wieder her.

Tipp: Im kostenlosen Azure-Tarif „schläft“ die App, wenn sie nicht benutzt wird. Der erste Aufruf kann bis zu einer Minute dauern. Deshalb braucht der Test mehrere Versuche.

## Aufgabe 2: GitHub-Release bei einem Versions-Tag

Wenn du ein Tag wie `v1.0.0` pushst, soll eine Release mit deiner fertigen App als ZIP-Datei entstehen. Das soll erst passieren, nachdem Deployment und Smoke-Test erfolgreich waren.

1. Suche im Marketplace nach **gh release** und öffne die Action **GH Release** von *softprops*. Lies im README nach, wie man Dateien anhängt und Release Notes automatisch erzeugen lässt.
2. Erweitere den Trigger, damit der Workflow auch bei Tags läuft:

```yaml
on:
  push:
    branches: [ "main" ]
    tags: [ "v*" ]
```

3. Lege einen neuen Job `release` an und ergänze die Lücken:

```yaml
  release:
    runs-on: ubuntu-latest
    needs: ____________            # erst nach erfolgreichem Deployment
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: ____________       # die Action muss eine Release anlegen dürfen
    steps:
      - name: Artefakt herunterladen
        uses: actions/download-artifact@v4
        with:
          name: .net-app
          path: app

      - name: ZIP-Datei erstellen
        run: cd app && zip -r ../weather-api-${{ github.ref_name }}.zip .

      - name: Release erstellen
        uses: ____________________
        with:
          files: ____________________
          generate_release_notes: true
```

4. Committe und pushe die Änderung auf `main`. Der Job `release` erscheint im Lauf als **übersprungen** (skipped). Erkläre, warum.
5. Lege jetzt ein Tag an und pushe es:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Achtung: Ein normales `git push` und der Push-Button in VS Code übertragen **keine Tags**. Das Tag musst du immer ausdrücklich mit `git push origin <tagname>` pushen. Ob es angekommen ist, siehst du mit `git ls-remote --tags origin`. Jede Versionsnummer gibt es nur einmal: Für den nächsten Versuch brauchst du ein neues Tag (`v1.0.1`, `v1.0.2` …).

6. Kontrolliere auf der Startseite deines Repositorys unter **Releases**, ob die Release mit der ZIP-Datei da ist.
7. **Experiment:** Kommentiere die Zeile mit `if:` im Job `release` aus (`#` davor). Ändere eine Kleinigkeit, z. B. in der README, und pushe **nur auf `main`, ohne Tag**.
    - Was passiert jetzt mit dem Job `release`? Welche Fehlermeldung steht im Log?
    - Wie heißt die ZIP-Datei in diesem Lauf? Woher kommt der Name?
    - Entferne das `#` wieder und pushe erneut. Wie wird der Job `release` jetzt angezeigt?

Tipp: Bei einem Tag-Push merkst du keinen Unterschied, denn dann ist die Bedingung sowieso erfüllt. Überlege, welchen Wert `github.ref` bei einem Push auf `main` hat (`refs/heads/main`) und welchen bei einem Tag-Push (`refs/tags/v1.0.0`).

## Aufgabe 3: Benachrichtigung auf Discord

Am Ende jedes Laufs soll eine Nachricht in deinem Discord-Kanal erscheinen: grün bei Erfolg, rot bei einem Fehler. Die Nachricht muss auch dann kommen, wenn ein Job vorher fehlgeschlagen ist.

1. Suche im Marketplace nach **discord** und öffne die Action **Actions Status Discord** von *sarisia*. Lies im README die Eingaben `webhook`, `status`, `title` und `description`.
2. Lege einen neuen Job `notify` an. Er wartet auf alle anderen Jobs und läuft immer, auch nach Fehlern:

```yaml
  notify:
    runs-on: ubuntu-latest
    needs: [ build, deploy, release ]
    if: ____________               # Tipp: eine Funktion, die "immer" bedeutet
    steps:
      - name: Discord-Nachricht senden
        uses: ____________________
        with:
          webhook: ____________________
          status: ${{ contains(needs.*.result, 'failure') && 'failure' || 'success' }}
          title: "Weather-API: ${{ github.ref_name }}"
          description: "Ausgelöst von ${{ github.actor }}"
```

3. Committe und kontrolliere, ob in Discord eine grüne Nachricht erscheint.
4. **Experiment:** Baue wie in Aufgabe 1 einen falschen Pfad in den Smoke-Test ein. Erscheint jetzt eine rote Nachricht? Stelle den richtigen Pfad danach wieder her.
5. Erkläre in eigenen Worten, was der Ausdruck bei `status:` macht.

## Abgabe und Kontrollfragen

**Abgabe**

- [ ] Link zu einem grünen Workflow-Lauf mit erfolgreichem Smoke-Test
- [ ] Link zur Release `v1.0.0` mit angehängter ZIP-Datei
- [ ] Screenshot einer grünen und einer roten Discord-Nachricht
- [ ] Antworten auf die Kontrollfragen

**Kontrollfragen**

1. Warum kann ein Deployment grün sein, obwohl die API nicht funktioniert?
2. Der Smoke-Test auf die Start-URL (ohne `/WeatherForecast`) liefert den Fehler 404. Schau in `Program.cs` nach: Warum gibt es dort keine Startseite und kein Swagger?
3. Warum steht `contents: write` nur beim Job `release` und nicht oben für den ganzen Workflow?
4. Was würde passieren, wenn der Job `notify` kein `if:` hätte und der Build fehlschlägt?
5. Warum steht hinter jeder Action eine Version wie `@v4`? Was könnte ohne diese Angabe passieren?

**Typische Fehler**

| Fehlermeldung oder Verhalten | Ursache |
| --- | --- |
| `Resource not accessible by integration` beim Release | `permissions: contents: write` fehlt im Job `release` |
| `GitHub Releases requires a tag` bei einem Push auf `main` | Die Bedingung `if: startsWith(github.ref, 'refs/tags/v')` fehlt im Job `release` |
| Release-Job immer „skipped“ oder Workflow startet beim Tag gar nicht | Das Tag wurde nicht gepusht (`git push` und VS Code übertragen keine Tags, `git push origin <tagname>` ist nötig) oder beginnt nicht mit `v` |
| `src refspec v1.0.0 does not match any` | Das Tag gibt es lokal nicht, z. B. weil es auf GitHub erstellt wurde oder einen Tippfehler hat. Lokale Tags anzeigen: `git tag` |
| Smoke-Test schlägt beim ersten Mal fehl, beim zweiten Mal nicht | App war im Ruhezustand: `max-attempts` oder `retry-delay` erhöhen |
| Keine Discord-Nachricht, Workflow trotzdem grün | Secret `DISCORD_WEBHOOK` fehlt, oder der Name ist im Secret bzw. im Workflow falsch geschrieben (z. B. `DISCORD_WEBHOO`). Ein unbekanntes Secret ist einfach leer, und die Action meldet keinen Fehler. |
| In Discord fehlt der Menüpunkt **Integrationen** | Dir fehlt auf diesem Server das Recht „Webhooks verwalten“. Lege einen eigenen Testserver an. |
| YAML-Fehler beim Start des Workflows | Einrückung prüfen: nur Leerzeichen, keine Tabs |
