# kimiboca-test-kb

Eine **Test-Wissensbasis** zum Ausprobieren des nächtlichen Bibliothekars
(lokyy-mcp / Kimiboca Modul 2). Enthält eine unverarbeitete Quelle in `RAW/`,
damit der Nachtlauf etwas zu destillieren hat, und die fertigen Workflows in
`.forgejo/workflows/`.

## So testest du (Forgejo)

1. Dieses Repo in dein Forgejo importieren (Migration from URL) oder als neues
   Repo pushen.
2. Im Repo **Actions aktivieren** (Einstellungen -> Actions).
3. **Secrets** setzen (Einstellungen -> Actions -> Geheimnisse):
   - `BASE_URL` = `https://openrouter.ai/api/v1`
   - `API_KEY` = dein OpenRouter-Key (PII-Guardrail im Konto AUS)
   - `MODELL` = `openrouter/auto`
4. Actions-Tab -> Workflow „Bibliothekar (Nachtlauf)" -> **Run workflow**.
5. Ergebnis: ein Pull Request, in dem aus der RAW-Quelle ein Wiki-Artikel
   destilliert wurde, mit Health-Report als PR-Beschreibung.
