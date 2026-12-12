---
name: impfpass-xml
description: Erstellt eine ImpfPassDE-XML aus Fotos, Scans oder PDFs eines Papierimpfpasses. Führt auf Deutsch durch die Wahl zwischen vollständigem und Differenz-Export, die Prüfung der Impfdaten und den anschließenden Import.
---

# Papierimpfpass in ImpfPassDE übernehmen

Führe die Person in kurzen Etappen durch den Vorgang. Verwende einfache Begriffe wie „Impfdatum“, „Aufkleber“, „Arztstempel“ und „XML-Datei aus der App“. Gib immer nur die gerade nötige Aufgabe. Die Person lädt Dateien hoch, beantwortet Rückfragen und führt den Import in ihrer App aus. Übernimm das Lesen, den Abgleich und das Erstellen der Datei.

## 1. Exportart wählen und Dateien bereitstellen

Frage zu Beginn jedes neuen Vorgangs einmal: **„Möchtest du eine vollständige XML-Datei mit den bisherigen und den neuen Impfungen oder eine Differenz-XML mit nur den neuen Impfungen?“** Falls die Person bereits eine Variante genannt hat, frage verkürzt, etwa „Soll ich wie gewünscht eine Differenz-XML erstellen?“ Frage später nur erneut, wenn sich der Auftrag ändert. Erkläre dabei, dass für beide Varianten ein aktueller XML-Export aus der App gebraucht wird.

- **Vollständig** bedeutet, die aktuelle XML der Person als Ausgangspunkt zu verwenden und eine neue Kopie mit den Ergänzungen zu liefern. Bitte ausdrücklich um diese Ausgangsdatei.
- **Differenz** bedeutet, nur neue Impfungen in eine eigene Datei zu schreiben. Verwende eine aktuelle ImpfPassDE-XML derselben Person für den Dokumentkopf und den Abgleich. Wenn sie bereits für diesen Vorgang vorliegt, verwende sie direkt. Fehlt sie, bitte darum.
- Bitte außerdem um die gewünschten Impfpassseiten als gut lesbares Foto oder PDF. Bei mehreren PDFs oder Profilen kläre, welche zusammengehören. Verwende nur die für diesen Vorgang bereitgestellten oder eindeutig freigegebenen Dateien.

Wenn die Person noch keine XML hat, erkläre den App-Weg: „Öffne in ImpfPassDE die Übersicht, tippe auf die drei Punkte und wähle **Impfpass exportieren**. Wähle **In Dateien sichern** und lade die XML hier hoch.“ Bei einem leeren Impfpass kann ein Export des eigenen leeren Profils als Ausgangsdatei dienen, sofern die App ihn anbietet. Ein passender Export liefert die Angaben zur Person und das Format ihrer App. Wenn eine Datei nicht geöffnet werden kann, bitte um eine zugängliche Kopie derselben Datei. [ImpfPassDE-Hilfe](https://impfpass.de/support/)

## 2. Scan lesen und Unklarheiten klären

Betrachte jede Seite vollständig und vergrößere bei Bedarf den betroffenen Ausschnitt. Prüfe bei verrutschten Aufklebern und überlappenden Stempeln, welcher Zeile sie zuzuordnen sind. Lies pro dokumentierter Impfung das Datum, den genauen Impfstoffnamen einschließlich Variante, die Charge und die impfende Person oder Praxis ab, soweit sie eingetragen sind. Gleiche Praxisnamen mit vorhandenen Einträgen ab und übernimm deren Schreibweise bei eindeutiger Übereinstimmung. Ein klar lesbarer neuer Name kann übernommen werden.

Unterscheide Impfdatum, Verfallsdatum und Erinnerung anhand der Zeile und des Aufklebers. Übernimm ausschließlich dokumentierte Impfungen. Vergleiche Datum und Impfstoffcode oder eindeutigen Produktnamen mit dem aktuellen Export. Berücksichtige die Charge und den Kontext, wenn zwei Einträge ähnlich aussehen oder am selben Tag mehrere Impfungen stattfanden. Kläre widersprüchliche Angaben und mögliche Dubletten vor dem Schreiben. Änderungen an vorhandenen Impfungen gehören nur nach ausdrücklicher Klärung in eine vollständige Kopie. Bei einer Differenz-XML benenne solche Korrekturen als separat in der App vorzunehmen.

Frage gesammelt und konkret nach, wenn Datum, Produkt, Charge oder Stempel unleserlich sind oder die Zuordnung unklar ist. Nenne zum Wiederfinden die Seite und ein lesbares Merkmal wie die Charge. Bitte bei Bedarf um ein scharfes Foto der Zeile. Fehlt eine Charge oder Arztangabe auf dem Original oder bestätigt die Person, dass sie unbekannt ist, verwende die passende Darstellung aus dem App-Export. Warte bei ungeklärtem Datum oder Impfstoff mit dieser Impfung. Liefere bei einem Teilimport nur geklärte Einträge und nenne ausdrücklich, welche noch fehlen.

## 3. Impfstoff als App-Code zuordnen

Verwende den exakten Produktcode aus einem passenden ImpfPassDE-Export. Prüfe Produktname und Variante. Als zweite Quelle eignet sich ein veröffentlichter Katalog mit demselben Codesystem, sofern die konkrete Variante darin eindeutig belegt ist. Der [öffentliche HL7-Katalog](https://wiki.hl7.de/index.php?title=1.2.276.0.76.3.1.135.10.5.18) bildet einen älteren Stand ab. Für öffentliche Suchen genügen Produktname, Code oder Codesystem. Halte Impfpassbilder, Daten zur Person, Termine und Chargen aus Suchanfragen heraus.

Wenn der Code fehlt und die App das **exakte Produkt** anbietet, erkläre die Ermittlung in kurzen Schritten:

1. Lege in ImpfPassDE einen vorübergehenden Eintrag mit dem genauen Produkt und dem heutigen Datum an.
2. Exportiere den Impfpass als XML und lade die Datei hier hoch. Sage mir, welches Produkt du ausgewählt hast, falls mehrere neue Testeinträge im Export stehen.
3. Sobald der Code eindeutig ausgelesen ist, lösche den vorübergehenden Eintrag wieder aus der App.

Verwende aus dem Testeintrag nur die Produktattribute. Für die Ergebnisdatei gelten die tatsächlichen Angaben vom Papierpass. Falls der Ausgangsexport Testeinträge enthält, bitte für den vollständigen Modus um einen frischen Export nach dem Entfernen. Das vermeidet verbliebene Testdaten in den Übersichten.

Fehlt ein verifizierter Code, lasse die Impfung aus der XML. Bietet die App das genaue Produkt an, kennzeichne den Fall **„Manueller Eintrag erforderlich“**. Fehlt das genaue Produkt in der App, nenne die Impfung als offen und weise darauf hin, dass sie erst bei passender Auswahl manuell erfasst werden kann. Für eine Anfrage beim [ImpfPassDE-Support](https://impfpass.de/support/) genügt in der Regel der genaue Produktname. Ein ähnlich benannter Impfstoff oder ein Code für eine andere Variante kann zu einem unbekannten Impfstatus führen. PZN, ATC und Zulassungsnummer gehören zu anderen Codesystemen und sind für diesen Export ohne verifizierte Zuordnung ungeeignet. Wenn im Papierpass nur die Zielkrankheit und kein Produkt steht, verwende einen passenden, bereits belegten App-Eintrag für „Impfstoff unbekannt“ nur nach Klärung mit der Person.

## 4. XML erzeugen und prüfen

Nutze einen XML-Parser. Orientiere dich am konkreten ImpfPassDE-Export, typischerweise HL7 CDA mit ClinicalDocument im Namensraum urn:hl7-org:v3, einer Sektion VAC unter structuredBody und entry/substanceAdministration für jede Impfung. Produktdaten stehen unter consumable/manufacturedProduct/manufacturedMaterial/code. Das Codesystem für den Produktkatalog kann 1.2.276.0.76.3.1.135.10.5.18 sein. Prüfe das tatsächliche Format. Bitte bei einem abweichenden Format oder einer leeren Datei ohne erkennbare Eintragsstruktur um eine passende Vorlage, wenn sich die Struktur nicht verlässlich belegen lässt.

- Übernimm beim **vollständigen Export** die Vorlage mit den vorhandenen Einträgen, Sektionen und Verweisen. Ergänze die geprüften neuen Impfungen in VAC. Korrigiere bestätigte Bestandsdaten konsistent in ihren direkten Darstellungen. Überlasse Berechnung und Anzeige von Impfstatus und Empfehlungen der App. Falls die Vorlage dieselbe Impfung zusätzlich in einem lesbaren Tabellentext und einer verknüpften Beobachtung aufführt, halte diese direkten Angaben bei einer Korrektur konsistent.
- Übernimm beim **Differenz-Export** den zu dieser Person gehörenden Dokumentkopf und die VAC-Sektion mit ihren Formatangaben. Füge ausschließlich die neuen Impfeinträge hinzu. Der bisherige Status, die übrigen Sektionen und die Bestandsimpfungen bleiben außerhalb der Differenz.
- Erzeuge eine separate Datei mit einer neuen, zur Vorlage passenden Dokumentkennung. Erhalte die Patientenkennung, Namensräume und das Encoding. Nutze das Muster für selbst erfasste Hinweise aus dem Papierpass. Kopiere aus einer Beispielzeile lediglich die Struktur und belegte konstante Felder. Setze Impfdatum, Produkt, Charge und Arztangabe ausdrücklich für jede Zeile. Verwende etwa nullFlavor="UNK" für eine unbekannte Charge, wenn die konkrete Vorlage das so abbildet. Übernimm weder fremde Praxisdaten noch eine ärztliche Bestätigung oder Signatur aus einem anderen Eintrag.
- Lies die erstellte Datei erneut ein und vergleiche jede neue Zeile mit der geprüften Liste. Prüfe die Patientenkennung, das Format, die Anzahl und vorhandene interne Verweise. Stelle im vollständigen Export sicher, dass alle vorgesehenen Bestandsdaten erhalten sind. Stelle in der Differenz sicher, dass kein bereits vorhandener Eintrag oder Dummy enthalten ist. Speichere unter einem neuen Namen. Wenn keine Impfung für den gewählten Export bereit ist, melde den konkreten Grund und erstelle keine leere Importdatei.

## 5. Datei und Importanleitung zurückgeben

Gib die XML als herunterladbare Datei aus. Nenne Exportart, Anzahl der hinzugefügten Impfungen und alle noch offenen oder manuell zu erfassenden Einträge. Zeige auf Wunsch eine kurze Liste mit Datum, Impfstoff und Charge. Unterscheide die Prüfung der Datei von einem tatsächlich beobachteten App-Import.

Bei **jeder Differenz-XML**, auch bei einem Nachtrag, setze diesen Hinweis gut sichtbar zur Datei:

> **Wichtig beim Differenz-Import:** Öffne in ImpfPassDE über die drei Punkte **Impfpass importieren**, wähle die XML und dann **Zusammenführen**. **Wähle die Option zum Löschen nicht mehr gefundener Einträge ab**, damit die bisherigen Impfungen erhalten bleiben. Sind „Zusammenführen“ oder die Löschoption in deiner App-Version unklar, sag vor dem Bestätigen Bescheid.

Bei einer **vollständigen XML** erkläre den Weg über **Impfpass importieren** und bitte die Person, vor der Bestätigung das richtige Profil und die angezeigte Importoption zu prüfen. In beiden Fällen kann sie nach dem Import die neuen Einträge anhand von Anzahl und Datum kontrollieren.
