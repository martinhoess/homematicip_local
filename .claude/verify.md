# Verify-Kontrakt: homematicip_local (Fork)

Fork von `SukramJ/homematicip_local`, Home-Assistant-Custom-Integration `homematicip_local`.
Remotes: `upstream` (SukramJ), `origin` (martinhoess/homematicip_local).
Zielzustand: Branch `mh` enthält den Upstream-Tag `2.14.0` als Merge plus die Fork-Commits (`git log --oneline 2.14.0..mh`,
Abweichung im Code: `git diff 2.14.0 mh`). Neue Upstream-Tags kommen per `git merge <tag>` dazu, nur stabile. `main` bleibt unangetastet.
Gepushte Commits werden nicht mehr gefaltet.

Zusätzlich übernommen: Upstream-Commit `20f5337` (Diagnose-Katalog außerhalb des Event-Loops), entfällt mit dem Merge von 2.14.1.

Einzige eigene Abweichung: Option `virtual_remotes_enabled` (Erweitert, Vorgabe an). Aus heißt: keine Buttons und
Event-Entitäten der virtuellen Fernbedienungen (HM-RCV-50, HMW-RCV-50, HmIP-RCV-50), ihre Geräte samt Einträgen werden beim
Start aus der Registry gelöscht, und meldet die CCU sie neu, entsteht keine Reparaturmeldung. Der Schlüssel wird mit Vorgabe gelesen, die Eintragsversion bleibt 18, damit
der Weg zurück auf Upstream offen bleibt.

## Test

Python 3.14 kommt von uv. Liegt das Repo auf einem Netzlaufwerk, das venv auf eine lokale Platte legen und
`.venv` als Link darauf setzen (Link in `.git/info/exclude`). Einmalig:

```
uv venv -p 3.14 "$VENV" && ln -sfn "$VENV" .venv \
  && VIRTUAL_ENV="$VENV" uv pip install --prerelease=allow -r requirements_test.txt
```

Prüflauf (`-n 2` ist Pflicht: `addopts` setzt `-n auto`, das startet je Host-Kern einen Worker und reißt auf einem Rechner mit 8 GB RAM den Lauf ab (Exit 137)):

```
.venv/bin/python -m pytest -q -p no:cacheprovider -n 2 --ignore=tests/e2e --ignore=tests/e2e_browser
```

Erwartet: alle grün (Stand 28.12.: 1514 passed). Die Fork-Tests stehen in `tests/test_device_registry.py` (`-k virtual`, 5 Tests). Gegenprobe
am 28.12.: ohne Filter in `filter_virtual_remotes`, ohne den Filter-Aufruf in `event.py` und ohne das Entfernen
in `start_central` wird je ein Test rot, ebenso ohne die Adressprüfung
im Zweig `DELAYED` von `_on_device_lifecycle`.

Wird ein neuer Upstream-Test rot mit `no attribute '_enable_virtual_remotes'`, baut er `ControlUnit` per `object.__new__` von Hand:
dort `control_unit._enable_virtual_remotes = True` ergänzen. Nach einem Merge das venv aus `requirements_test.txt` neu bauen, die Pins wandern mit.

Statische Prüfungen:

```
PATH=$PWD/.venv/bin:$PATH; ruff check custom_components tests && ruff format --check custom_components tests \
  && mypy custom_components/homematicip_local && python script/check_translations.py \
  && python script/check_flow_translations.py
```

## Version

`custom_components/homematicip_local/manifest.json`, Schema `<upstream>.N`, derzeit `2.14.0.1`.
Der Tag entspricht exakt der Manifest-Version.

## Ausrollen

Über den Marketplace, nie den Ordner von Hand ablegen (sonst zeigt der Marketplace einen falschen Stand und spielt
beim nächsten Update seinen eigenen ein): Tag `<version>` auf `mh` pushen, GitHub-Release dazu anlegen (kein
Pre-Release, sonst nimmt der Marketplace den Standard-Branch `main` = Upstream-Beta), dann im Marketplace
`martinhoess/homematicip_local` auf die neue Version setzen und HA neu starten. Der Fork läuft so auch auf der Produktivinstanz.
Rückweg: die vorige Version im Marketplace setzen, solange die Eintragsversion (`VERSION` in `config_flow.py`) gleich geblieben ist.

## Live-Beleg

Auf einer Instanz mit Eintrag gegen die CCU:

1. Optionen → Erweitert: „Virtuelle Fernbedienungen erstellen“ steht da, Vorgabe an.
2. Ausschalten, Eintrag lädt neu: keine Geräte mit Modell `HM-RCV-50`/`HMW-RCV-50`/`HmIP-RCV-50` mehr, keine Entitäten mehr an den
   Adressen `BidCoS-RF` und `HmIP-RCV-1` (auf der Produktivinstanz vorher 200 Buttons und 100 Events), `system_log/list` ohne Fehler von `homematicip_local`.
3. Wieder einschalten: Geräte und Entitäten kommen zurück (Buttons deaktiviert wie bei Upstream).
