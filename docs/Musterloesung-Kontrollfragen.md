# Musterlösung: Kontrollfragen und Experimente

Zum Aufgabenblatt „GitHub Actions erweitern – Smoke-Test, Release & Discord“. Die Antworten sind so formuliert, wie eine gute Schülerantwort aussehen könnte. Gleichwertige Formulierungen sind natürlich ebenfalls richtig.

## Kontrollfragen

**1. Warum kann ein Deployment grün sein, obwohl die API nicht funktioniert?**

Die Deploy-Action prüft nur, ob die Dateien erfolgreich zu Azure hochgeladen wurden. Ob die App danach startet und auf Anfragen antwortet, testet sie nicht. Die App kann zum Beispiel beim Start abstürzen, eine falsche Konfiguration haben oder eine Route nicht kennen. Erst der Smoke-Test ruft die API wirklich auf und erkennt solche Fehler.

**2. Der Smoke-Test auf die Start-URL liefert 404. Warum gibt es keine Startseite und kein Swagger?**

In `Program.cs` werden `UseSwagger()` und `UseSwaggerUI()` nur aufgerufen, wenn `app.Environment.IsDevelopment()` wahr ist. In Azure läuft die App in der Umgebung „Production“, deshalb ist Swagger dort ausgeschaltet. Eine Startseite gibt es auch nicht: Der einzige Controller hat die Route `[Route("[controller]")]` und ist deshalb nur unter `/WeatherForecast` erreichbar. Für `/` gibt es keinen Endpunkt, also antwortet der Server mit 404 Not Found.

**3. Warum steht `contents: write` nur beim Job `release` und nicht oben für den ganzen Workflow?**

Nach dem Prinzip der minimalen Rechte (Least Privilege) bekommt jeder Job nur die Rechte, die er wirklich braucht. Nur der Job `release` muss etwas im Repository anlegen, nämlich die Release. Die anderen Jobs führen fremde Actions und Code aus. Hätten sie Schreibrechte, könnte eine fehlerhafte oder bösartige Action das Repository verändern, zum Beispiel Code oder Tags überschreiben.

**4. Was würde passieren, wenn der Job `notify` kein `if:` hätte und der Build fehlschlägt?**

Ohne `if:` gilt automatisch `if: success()`: Ein Job läuft nur, wenn alle Jobs aus `needs` erfolgreich waren. Schlägt der Build fehl, werden `deploy`, `release` und auch `notify` übersprungen. Man bekäme also genau dann keine Nachricht, wenn etwas schiefgeht, und gerade dann ist sie am wichtigsten. Mit `if: always()` läuft `notify` in jedem Fall.

Zusatz: Bei einem normalen Push auf `main` wird `release` übersprungen. Ohne `if: always()` würde `notify` deshalb sogar bei einem erfolgreichen Lauf auf `main` übersprungen.

**5. Warum steht hinter jeder Action eine Version wie `@v4`? Was könnte ohne diese Angabe passieren?**

Die Version legt fest, welcher Stand der Action verwendet wird. So läuft der Workflow jedes Mal gleich, auch wenn die Entwickler die Action weiterentwickeln. Würde man immer den neuesten Stand nehmen (z. B. `@main`), könnte eine neue Version Eingaben umbenennen oder anders funktionieren. Der Workflow ginge dann plötzlich kaputt, ohne dass man selbst etwas geändert hat. Außerdem könnte bösartiger Code in die Action gelangen und automatisch mitlaufen. Am sichersten ist es, eine Action auf einen bestimmten Commit-Hash festzulegen, weil sich ein Hash nicht nachträglich ändern lässt.

## Experimente

**Aufgabe 1, Schritt 6: Falscher Pfad `/WeatherForecastXYZ`**

Das Deployment selbst klappt, aber der Smoke-Test bekommt bei jedem der 5 Versuche die Antwort 404 und schlägt fehl. Dadurch wird der Job `deploy` rot und mit ihm der ganze Workflow. Die App ist zwar online, aber der Workflow meldet zu Recht, dass die erwartete Funktion nicht erreichbar ist.

**Aufgabe 2, Schritt 4: Warum ist `release` bei einem Push auf `main` „skipped“?**

Bei einem Push auf `main` hat `github.ref` den Wert `refs/heads/main`. Die Bedingung `startsWith(github.ref, 'refs/tags/v')` ist deshalb falsch, und GitHub überspringt den Job. Nur bei einem Tag-Push (z. B. `refs/tags/v1.0.0`) ist sie wahr.

**Aufgabe 2, Schritt 7: `if:` auskommentiert, Push auf `main`**

- Der Job `release` läuft jetzt auch bei einem normalen Push. Der Schritt „Release erstellen“ schlägt fehl, weil eine GitHub-Release immer ein Tag braucht (Meldung: „GitHub Releases requires a tag“).
- Die ZIP-Datei heißt `weather-api-main.zip`. Der Name kommt aus `github.ref_name`, und das ist bei einem Branch-Push der Branchname `main`, bei einem Tag-Push dagegen der Tagname, z. B. `v1.0.0`.
- Mit dem `if:` wird der Job wieder als „skipped“ angezeigt, und der Lauf bleibt grün.

**Aufgabe 3, Schritt 4: Falscher Pfad im Smoke-Test**

Der Job `deploy` schlägt fehl, und `release` wird übersprungen. Weil `notify` die Bedingung `if: always()` hat, läuft er trotzdem. In `needs.*.result` steht jetzt `failure`, deshalb wird die Nachricht in Discord rot.

**Aufgabe 3, Schritt 5: Was macht der Ausdruck bei `status:`?**

`needs.*.result` liefert eine Liste mit den Ergebnissen aller Jobs, auf die `notify` wartet, zum Beispiel `['success', 'failure', 'skipped']`. `contains(..., 'failure')` prüft, ob darin irgendwo `failure` vorkommt. Der Teil `&& 'failure' || 'success'` funktioniert wie ein Wenn-Dann-Sonst: Ist ein Fehler dabei, wird der Status `failure` und die Nachricht rot. Sonst wird er `success` und die Nachricht grün. In C# würde man `results.Contains("failure") ? "failure" : "success"` schreiben.
