# Vergleichstool – Datenabgleich für Excel

Ein einzelnes HTML-Dokument zum Abgleichen von Excel- und CSV-Listen. Läuft vollständig im Browser, ohne Installation und ohne Internetverbindung. Die Dateien verlassen den Computer nicht.

Oberfläche auf Deutsch, Englisch und Türkisch.

## Starten

`Vergleichstool.html` per Doppelklick im Browser öffnen (Chrome, Edge, Firefox oder Safari).

## Aufgaben

| Aufgabe | Wofür |
|---|---|
| **Daten übernehmen** | Hauptliste um Angaben aus einer zweiten Liste ergänzen, z. B. Kunde, Datum und Vertragsnummer per IMEI. Die Excel-Datei enthält alle Blätter der Hauptliste, eingetragene Werte sind gelb und fett markiert, das Blatt „Änderungen“ listet alle Einträge. |
| **Zwei Dateien vergleichen** | Beträge, Zahlen, Datumsangaben oder Texte zweier Listen über eine Referenz abgleichen. |
| **Fehlende Zeilen ergänzen** | Eine Liste um die Zeilen ergänzen, die nur in der anderen stehen. Alle Blätter bleiben erhalten. |
| Fehlende Zeilen finden | Zeilen, die nur in einer der beiden Dateien vorkommen. |
| Versionen vergleichen | Was sich zwischen alter und neuer Fassung einer Liste geändert hat. |
| Zwei Spalten vergleichen | Soll und Ist in derselben Datei. |

Weitere Funktionen: automatische Erkennung von Überschriftenzeile und Referenzspalte, Zeitraumfilter, Ausschlussregeln, Vorlagen, Bericht zum Drucken, Export als Excel oder CSV, helles und dunkles Design.

**Meine Dateien** (linke Spalte): hochgeladene Dateien und heruntergeladene Ergebnisse werden im Browser gespeichert, lassen sich umbenennen, erneut laden oder löschen. Gespeichert wird nur in diesem Browser auf diesem Computer.

## Beispieldaten

Der Ordner `beispieldaten` enthält erfundene Testdateien und eine Anleitung mit den erwarteten Ergebnissen (`TEST-REHBERI.txt`, Türkisch).

## Technik

Reines HTML, CSS und JavaScript in einer Datei. Zum Lesen und Schreiben von Excel-Dateien sind eingebettet:

- [SheetJS Community Edition](https://sheetjs.com) 0.18.5 (Apache-2.0)
- [xlsx-js-style](https://github.com/gitbrent/xlsx-js-style) 1.2.0 (Apache-2.0)

---

## Türkçe

Excel ve CSV listelerini karşılaştırmak için tek bir HTML dosyası. Tamamen tarayıcıda çalışır; kurulum ve internet gerekmez, dosyalar bilgisayardan çıkmaz. `Vergleichstool.html` dosyasını çift tıklayıp açman yeterli. Arayüz dili sağ üstten seçilir (DE / EN / TR).
