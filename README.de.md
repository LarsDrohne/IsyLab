# IsyLab-Austauschformat - CIPP-Laboraustausch leicht gemacht

IsyLab ist ein digitales Austauschformat für finale Laborprüfergebnisse im Kontext von Cured-In-Place-Pipe (CIPP) Installationen.

Das Austauschformat wurde geschaffen, um die Kommunikation von Laborprüfdaten bei CIPP-Installationen zu standardisieren und zu rationalisieren. In der Vergangenheit wurden Laborparameter über unstandardisierte Formate oder als Papierberichte ausgetauscht, was langsame Prozesse und manuelle Dateneingabefehler verursachte. IsyLab ersetzt die manuelle Übertragung durch das Angebot eines generischen Formats. Das Ziel ist eine verbesserte Austausch-Effizienz, weniger Transkriptionsfehler und eine maschinell überprüfbare strukturelle Korrektheit.

## 1. Anwendungsbereich und Entwurfsziele

IsyLab konzentriert sich strikt auf die effiziente und strukturierte Übertragung verwertbarer Labordaten. Es tauscht finale Ergebniswerte, finale Bewertungen, relevante Versuchsbedingungen, Probenreferenzen und zusammenfassende Bewertungen auf Vorgangsebene aus.

Das Format ist speziell für den automatisierten Austausch zwischen Laborsoftware und der führenden CIPP-Management-Software [Mate](https://mate.syscribe.de/login "https://mate.syscribe.de/login") konzipiert.

**IsyLab ist für folgende Zwecke konzipiert:**

- Reduzierung der manuellen Übertragung finaler CIPP-Laborergebnisse.
- Bereitstellung einer stabilen Hierarchie: `Procedure` (Vorgang) -> `Specimen` (Probe) -> `Test` (Prüfung) -> `Parameter`.
- Lokale Zusammenführung von Ergebniswerten, Einheiten, Grenzwerten und Bewertungen.
- Unterstützung von XML- und JSON-Austausch.
- Unterstützung strenger struktureller Validierung durch XSD und JSON-Schema.
- Verwendung von UCUM-Einheitencodes für maschinenlesbare Einheiten.
- Ermöglichung flexibler Austauschebenen (z. B. Austausch finaler Ergebnisse ohne zwingende Proben- oder Prüfdetails).
- Unterstützung der Verknüpfung externer Dokumente, wie beispielsweise Prüfkurven oder Fotodokumentationen, auf verschiedenen Hierarchieebenen.

**IsyLab implementiert derzeit nicht (möglicher zukünftiger Umfang):**

- Übertragung von Rohmessdaten und kontinuierlichen Diagrammen (z. B. roh erfasste Auswertungskurven).
- Detaillierte Modelle für Messunsicherheiten.
- Vollständige Berechnungshistorien und mathematische Zwischenschritte.
- Erweiterte Audit-Trails für die vollständige Rückverfolgbarkeit der Datenherkunft.

**IsyLab ist ausdrücklich nicht für folgende Zwecke konzipiert:**

- Visuell formatierte, menschenlesbare Laborberichte vollständig zu ersetzen.
- Als interne Datenbank für die Verwaltung von Laborressourcen zu fungieren (z. B. Gerätekalibrierung, Gerätemetadaten oder Personalzuweisung).
- Die wissenschaftliche Richtigkeit der exportierten Laborwerte zu garantieren (das exportierende System bleibt für die Datengenauigkeit verantwortlich).

## 2. Formatstruktur

### 2.1 Wurzelstruktur (Root)

#### 2.1.1 XML-Wurzel

```xml
<IsyLab version="1.0">
    <Header>
        ...
    </Header>
    <Procedures>
        ...
    </Procedures>
</IsyLab>
```

#### 2.1.2 JSON-Wurzel

```json
{
    "type": "IsyLab",
    "version": "1.0",
    "header": {},
    "procedures": []
}
```

### 2.2 Header (Kopfdaten)

Der Header enthält Export-Metadaten.

#### 2.2.1 XML

```xml
<Header>
    <ExportSoftware>ExampleLabSoftware Pro V2.5.1</ExportSoftware>
    <GenerationTime>2024-10-26T14:32:00Z</GenerationTime>
</Header>
```

#### 2.2.2 JSON

```json
"header": {
    "exportSoftware": "ExampleLabSoftware Pro V2.5.1",
    "generationTime": "2024-10-26T14:32:00Z"
}
```

#### 2.2.3 Felder

| Feld                                | Erforderlich | Typ               | Beschreibung                                  |
| :---------------------------------- | :----------- | :---------------- | :-------------------------------------------- |
| `ExportSoftware` / `exportSoftware` | Ja           | Text              | Name und Version der exportierenden Software. |
| `GenerationTime` / `generationTime` | Ja           | Datum und Uhrzeit | UTC-Zeitstempel der Generierung.              |

### 2.3 Procedure (Vorgang)

Ein Vorgang (`Procedure`) repräsentiert einen mit Mate verknüpften Prüfvorgang.

#### 2.3.1 XML

```xml
<Procedure mateId="00001X1">
    ...
</Procedure>
```

#### 2.3.2 JSON

```json
{
    "mateId": "00001X1"
}
```

#### 2.3.3 Felder

| Feld                              | Erforderlich | Typ    | Beschreibung                                                                                           |
| :-------------------------------- | :----------- | :----- | :----------------------------------------------------------------------------------------------------- |
| `mateId`                          | Ja           | Text   | Installationsidentifikator in [Mate](https://mate.syscribe.de/login "https://mate.syscribe.de/login"). |
| `ProcedureData` / `procedureData` | Nein         | Objekt | Kontext-Metadaten.                                                                                     |
| `Specimens` / `specimens`         | Nein         | Array  | Entnommene Proben und Prüfdetails.                                                                     |
| `FinalResult` / `finalResult`     | Ja           | Objekt | Finale Bewertung auf Vorgangsebene.                                                                    |
| `Documents` / `documents`         | Nein         | Array  | Verknüpfte Dokumente.                                                                                  |

Ein Vorgang darf auch nur ein finales Ergebnis beinhalten und keine Probendaten aufweisen.

### 2.4 Procedure data (Vorgangsdaten)

Vorgangsdaten enthalten leichtgewichtige Kontextfelder.

#### 2.4.1 Felder

| Feld                            | Erforderlich | Typ  | Beschreibung                                  |
| :------------------------------ | :----------- | :--- | :-------------------------------------------- |
| `Laboratory` / `laboratory`     | Nein         | Text | Name des Labors.                              |
| `Client` / `client`             | Nein         | Text | Name des Kunden.                              |
| `ReportNumber` / `reportNumber` | Nein         | Text | Referenznummer des offiziellen Laborberichts. |

### 2.5 Specimen (Probe)

Eine Probe repräsentiert ein physisch entnommenes Muster.

#### 2.5.1 Felder

| Feld                                                  | Erforderlich | Typ             | Beschreibung                                                                      |
| :---------------------------------------------------- | :----------- | :-------------- | :-------------------------------------------------------------------------------- |
| `id`                                                  | Ja           | Text            | Identifikator der Probe innerhalb des Vorgangs.                                   |
| `ExtractionDate` / `extractionDate`                   | Ja           | Datum           | Datum der Entnahme.                                                               |
| `ExtractionTime` / `extractionTime`                   | Nein         | Uhrzeit         | Uhrzeit der Entnahme in UTC.                                                      |
| `ExtractionLocation` / `extractionLocation`           | Ja           | Objekt          | Ort der Entnahme.                                                                 |
| `ExtractionDistance` / `extractionDistance`           | Nein         | Objekt          | Stationierung der Entnahme (Längsentfernung vom Startknoten).                     |
| `ExtractionClockPosition` / `extractionClockPosition` | Nein         | Uhrzeitposition | Radiale Rohrposition von `01:00` bis `12:59`.                                     |
| `SampleOrientation` / `sampleOrientation`             | Nein         | Text            | Ausrichtung der Schnittprobe. Zulässige Werte: `longitudinal`, `circumferential`. |
| `Tests` / `tests`                                     | Nein         | Array           | An der Probe durchgeführte Prüfungen.                                             |
| `Documents` / `documents`                             | Nein         | Array           | Verknüpfte Dokumente.                                                             |

### 2.6 Extraction location (Entnahmeort)

#### 2.6.1 Felder

| Feld            | Erforderlich | Typ  | Zulässige Werte        | Beschreibung                     |
| :-------------- | :----------- | :--- | :--------------------- | :------------------------------- |
| `Type` / `type` | Ja           | Text | `Section`, `Manhole`   | Art der referenzierten Struktur. |
| `Name` / `name` | Ja           | Text | Jeder nicht-leere Text | Identifikator der Struktur.      |

### 2.7 Test (Prüfung)

Eine Prüfung (`Test`) repräsentiert einen finalen Labor-Ergebnissatz für eine Probe.

#### 2.7.1 Felder

| Feld                        | Erforderlich | Typ     | Beschreibung                                              |
| :-------------------------- | :----------- | :------ | :-------------------------------------------------------- |
| `id`                        | Ja           | Text    | Eindeutiger Prüfungsidentifikator innerhalb des Vorgangs. |
| `name`                      | Ja           | Text    | Prüfungsidentifikator.                                    |
| `Standard` / `standard`     | Ja           | Text    | Angewandte Norm oder Methodenbezeichnung.                 |
| `TestDate` / `testDate`     | Ja           | Datum   | Datum der Prüfung.                                        |
| `TestTime` / `testTime`     | Nein         | Uhrzeit | Uhrzeit der Prüfung in UTC.                               |
| `Conditions` / `conditions` | Nein         | Array   | Versuchsbedingungen / Aufbau.                             |
| `Parameters` / `parameters` | Ja           | Array   | Finale Ergebnisparameter.                                 |
| `Documents` / `documents`   | Nein         | Array   | Verknüpfte Dokumente.                                     |

### 2.8 Condition (Bedingung)

Eine Bedingung ist ein Wert der Versuchs- oder Testumgebung. Bedingungen dienen als informative Eingaben und beinhalten keine Bewertungen.

#### 2.8.1 Felder

| Feld                     | Erforderlich | Typ       | Beschreibung                    |
| :----------------------- | :----------- | :-------- | :------------------------------ |
| `name`                   | Ja           | Text      | Identifikator der Bedingung.    |
| `NumericValue` / `value` | Ja           | Zahl      | Numerischer Wert der Bedingung. |
| `Unit` / `unit`          | Ja           | UCUM-Code | UCUM-Einheitencode.             |

### 2.9 Parameter

Ein Parameter ist die granularste Ebene der finalen Ergebnisse.

#### 2.9.1 Felder

Ein Parameter muss genau einen finalen Ergebniswert enthalten.

In XML wird der Wert durch eines der typisierten Wertelemente dargestellt:

- `NumericValue`
- `TextValue`

In JSON wird der Wert durch die einzelne Eigenschaft `value` mit dem nativen JSON-Typ dargestellt.

| Feld                        | Erforderlich                   | Typ             | Beschreibung                                                        |
| :-------------------------- | :----------------------------- | :-------------- | :------------------------------------------------------------------ |
| `id`                        | Ja                             | Text            | Eindeutiger Parameterbezeichner innerhalb des Verfahrens.           |
| `name`                      | Ja                             | Text            | Parameterbezeichner.                                                |
| `NumericValue` / `value`    | Ein Wert ist erforderlich      | Zahl            | Numerischer finaler Ergebniswert.                                   |
| `TextValue` / `value`       | Ein Wert ist erforderlich      | Text            | Textueller finaler Ergebniswert.                                    |
| `Unit` / `unit`             | Nur für numerische Werte nötig | UCUM-Code       | Einheit für numerische Werte. Bei qualitativen Werten entfällt sie. |
| `Limit` / `limit`           | Nein                           | Objekt          | Grenzwertdefinition für die Bewertung.                              |
| `Evaluation` / `evaluation` | Ja                             | Bewertungs-Enum | Bewertung dieses Parameters.                                        |
| `Documents` / `documents`   | Nein                           | Array           | Verknüpfte Dokumente.                                               |

XML-Wertregeln:

- `NumericValue` muss für quantitative numerische Werte verwendet werden.
- `TextValue` muss für textuelle qualitative Werte verwendet werden.
- Genau eines der Elemente `NumericValue` oder `TextValue` muss vorhanden sein.
- `Unit` ist erforderlich, wenn `NumericValue` verwendet wird.
- `Unit` muss entfallen, wenn `TextValue` verwendet wird.

JSON-Wertregeln:

- Numerische Werte müssen JSON-Zahlen sein.
- Textwerte müssen JSON-Strings sein.
- `unit` ist erforderlich, wenn `value` eine Zahl ist.
- `unit` muss entfallen, wenn `value` ein String ist.

#### 2.9.2 Bewertungswerte (Evaluation)

Zulässige Werte:

```text
pass
fail
not_evaluated
```

### 2.10 Limit (Grenzwert)

Ein Grenzwert definiert, wie ein Parameterwert bewertet wird.

#### 2.10.1 Operatoren für Einzelwerte

Zulässige Operatoren für Einzelwerte:

```text
greater_than
greater_or_equal
less_than
less_or_equal
equal
not_equal
```

Beispiel-XML:

```xml
<Limit>
    <Operator>greater_or_equal</Operator>
    <NumericValue>10000.0</NumericValue>
    <Unit>MPa</Unit>
</Limit>
```

Beispiel-JSON:

```json
"limit": {
    "operator": "greater_or_equal",
    "value": 10000.0,
    "unit": "MPa"
}
```

#### 2.10.2 Bereichsoperatoren

Zulässige Bereichsoperatoren:

```text
between
outside
```

Beispiel-XML:

```xml
<Limit>
    <Operator>between</Operator>
    <MinNumericValue>3.0</MinNumericValue>
    <MaxNumericValue>5.0</MaxNumericValue>
    <Unit>mm</Unit>
</Limit>
```

Beispiel-JSON:

```json
"limit": {
    "operator": "between",
    "minNumericValue": 3.0,
    "maxNumericValue": 5.0,
    "unit": "mm"
}
```

#### 2.10.3 Auswahl-Operator (One-of)

Zulässiger Listenoperator:

```text
one_of
```

Beispiel-XML:

```xml
<Limit>
    <Operator>one_of</Operator>
    <AllowedValues>
        <TextAllowedValue>EP</TextAllowedValue>
        <TextAllowedValue>UP</TextAllowedValue>
        <TextAllowedValue>VE</TextAllowedValue>
    </AllowedValues>
</Limit>
```

Beispiel-JSON:

```json
"limit": {
    "operator": "one_of",
    "allowedValues": ["EP", "UP", "VE"]
}
```

In XML werden erlaubte Werte durch typisierte Elemente dargestellt:

- `NumericAllowedValue`
- `TextAllowedValue`

In JSON werden erlaubte Werte als native JSON-Zahlen oder JSON-Strings dargestellt.

### 2.11 Final result (Endergebnis)

Das Endergebnis ist eine einfache Zusammenfassung auf Vorgangsebene. Es verweist absichtlich nicht auf spezifische Proben, Testdetails oder Parameter. Dies unterstützt eine einfache Übernahme und erlaubt den Austausch finaler Ergebnisse auch ohne Angaben zu einzelnen Proben.

#### 2.11.1 Felder

| Feld                                      | Erforderlich | Typ             | Beschreibung                             |
| :---------------------------------------- | :----------- | :-------------- | :--------------------------------------- |
| `OverallEvaluation` / `overallEvaluation` | Ja           | Bewertungs-Enum | Gesamtergebnis des Vorgangs.             |
| `TestSummaries` / `testSummaries`         | Nein         | Array           | Zusammenfassende Ergebnisse pro Prüfung. |

#### 2.11.2 Test summary (Prüfungszusammenfassung)

| Feld                        | Erforderlich | Typ             | Beschreibung                                         |
| :-------------------------- | :----------- | :-------------- | :--------------------------------------------------- |
| `name`                      | Ja           | Text            | Name der Prüfung.                                    |
| `Evaluation` / `evaluation` | Ja           | Bewertungs-Enum | Zusammenfassende Bewertung für diesen Prüfungsnamen. |
| `Documents` / `documents`   | Nein         | Array           | Verknüpfte Dokumente.                                |

### 2.12 Document (Dokument)

Ein Dokument repräsentiert eine verknüpfte Referenz auf eine externe Datei, wie z. B. eine Prüfkurve, eine Rohdatentabelle oder einen fotografischen Nachweis.

#### 2.12.1 Felder

| Feld                      | Erforderlich | Typ  | Beschreibung                                           |
| :------------------------ | :----------- | :--- | :----------------------------------------------------- |
| `PathOrUrl` / `pathOrUrl` | Ja           | Text | Dateipfad oder Web-URL zur Quelle des Dokuments.       |
| `Name` / `name`           | Nein         | Text | Menschenlesbarer Name oder Beschreibung des Dokuments. |

Relative URLs werden relativ zum Speicherort des Austauschdokuments aufgelöst. Importer dürfen Remote-URLs nicht automatisch abrufen, es sei denn, dies wurde ausdrücklich konfiguriert. Pfade, die das Durchlaufen übergeordneter Verzeichnisse beinhalten, sollten abgelehnt werden.

### 2.13 Standard-CIPP-Prüfmatrix

#### 2.13.1 Prüfungen und Parameter

| Prüfungsname (`name`)       | Parametername (`name`)     | Wert-Typ | Einheit | Anmerkungen                                                  |
| :-------------------------- | :------------------------- | :------- | :------ | :----------------------------------------------------------- |
| `FlexuralModulus`           | `FlexuralModulus`          | Zahl     | `MPa`   | Finaler Biegemodul.                                          |
| `FlexuralStrength`          | `FlexuralStrength`         | Zahl     | `MPa`   | Finale Biegefestigkeit.                                      |
| `WallThickness`             | `CompositeThickness`       | Zahl     | `mm`    | Verbundwanddicke.                                            |
| `WallThickness`             | `TotalThickness`           | Zahl     | `mm`    | Gesamtwanddicke.                                             |
| `CreepTendency`             | `CreepTendency`            | Zahl     | `%`     | Finale Kriechneigung.                                        |
| `CircumferentialModulus`    | `CircumferentialModulus`   | Zahl     | `MPa`   | Finaler Ring-E-Modul.                                        |
| `InitialRingStiffness`      | `InitialRingStiffness`     | Zahl     | `Pa`    | Finale Anfangsringsteifigkeit.                               |
| `Density`                   | `Density`                  | Zahl     | `g/cm3` | Finale Dichte.                                               |
| `WaterTightness`            | `WaterTightnessResult`     | Text     | keine   | Zulässige Werte: `tight`, `leaking`.                         |
| `WaterTightness`            | `LeakageRate`              | Zahl     | `L/m2`  | Optionale quantitative Leckrate.                             |
| `ResidualStyrene`           | `SampleWeight`             | Zahl     | `mg`    | Informatives Probengewicht.                                  |
| `ResidualStyrene`           | `StyreneContentWeight`     | Zahl     | `mg/kg` | Styrolgehalt nach Gewicht.                                   |
| `ResidualStyrene`           | `StyreneContentPercent`    | Zahl     | `%`     | Styrolgehalt in Prozent.                                     |
| `Calcination`               | `ResinContent`             | Zahl     | `%`     | Harzgehalt.                                                  |
| `Calcination`               | `GlassContent`             | Zahl     | `%`     | Glasgehalt.                                                  |
| `Calcination`               | `AggregateContent`         | Zahl     | `%`     | Zuschlagstoffgehalt.                                         |
| `Calcination`               | `TotalResidue`             | Zahl     | `%`     | Gesamtrückstand.                                             |
| `SpectralAnalysis`          | `IdentifiedResinType`      | Text     | keine   | Zulässige Werte: `EP`, `UP`, `VE`, `PU`, `unknown`, `other`. |
| `DynamicMechanicalAnalysis` | `StorageModulus`           | Zahl     | `MPa`   | Speichermodul.                                               |
| `ThermalAnalysis`           | `TG1`                      | Zahl     | `Cel`   | Glasübergangstemperatur 1.                                   |
| `ThermalAnalysis`           | `TG2`                      | Zahl     | `Cel`   | Glasübergangstemperatur 2.                                   |
| `ThermalAnalysis`           | `DeltaTG`                  | Zahl     | `K`     | Differenz zwischen den Glasübergangstemperaturen.            |
| `ThermalAnalysis`           | `EnthalpyValue`            | Zahl     | `J/g`   | Numerischer Enthalpiewert.                                   |
| `ThermalAnalysis`           | `ReactionType`             | Text     | keine   | Zulässige Werte: `exotherm`, `endotherm`.                    |
| `LongTermReduction`         | `LongTermReductionPercent` | Zahl     | `%`     | Langzeitminderung in Prozent.                                |

#### 2.13.2 Standardbedingungen

| Prüfungsname (`name`) | Bedingungsname (`name`) | Wert-Typ | Einheit | Anmerkungen |
| :-------------------- | :---------------------- | :------- | :------ | :---------- |
| `WaterTightness`      | `TestDuration`          | Zahl     | `min`   | Prüfdauer.  |
| `WaterTightness`      | `TestPressure`          | Zahl     | `bar`   | Prüfdruck.  |

## 3. Formatregeln

### 3.1 Datums- und Zeitregeln

IsyLab verwendet ein striktes ISO 8601-Profil.

#### 3.1.1 Datumswerte

Datumswerte müssen folgendes Format aufweisen:

```text
YYYY-MM-DD
```

Beispiel:

```text
2024-05-14
```

Zutreffende Felder:

- `ExtractionDate`
- `TestDate`
- `extractionDate`
- `testDate`

#### 3.1.2 Zeitwerte

Zeitangaben müssen in UTC mit Sekunden angegeben werden. Bruchteile von Sekunden sind zulässig, aber optional.

```text
hh:mm:ssZ
hh:mm:ss.sssZ
```

Beispiele:

```text
13:30:00Z
13:30:00.123Z
```

Anwendbare Felder:

- `ExtractionTime`
- `TestTime`
- `extractionTime`
- `testTime`

Ungültige Beispiele:

```text
13:30Z
13:30
13:30:00
```

#### 3.1.3 Datums- und Zeitwerte (Date-time)

Datums- und Zeitangaben müssen in UTC mit Sekunden angegeben werden. Bruchteile von Sekunden sind zulässig, aber optional.

```text
YYYY-MM-DDThh:mm:ssZ
YYYY-MM-DDThh:mm:ss.sssZ
```

Beispiele:

```text
2024-10-26T14:32:00Z
2024-10-26T14:32:00.123Z
```

Anwendbare Felder:

- `GenerationTime`
- `generationTime`

Ungültige Beispiele:

```text
2024-10-26T14:32Z
2024-10-26 14:32:00Z
2024-10-26T14:32:00+01:00
```

Alle Datums- und Zeitangaben müssen vor dem Export in UTC umgewandelt werden.

### 3.2 Dezimal- und Numerikregeln

#### 3.2.1 XML

Numerische Parameterwerte in XML müssen das Element `NumericValue` verwenden.

Numerische Grenzwerte, Bedingungswerte, Entnahmedistanzen und numerische Parameterwerte speichern Zahlen in XML als Elementtext.

Numerische XML-Werte müssen diese lexikalische Darstellung verwenden:

```text
-?[0-9]+(\.[0-9]+)?
```

Beispiele:

```text
12500
12500.0
-2.5
0.65
```

Als Dezimaltrennzeichen muss ein Punkt verwendet werden.

Ungültige Beispiele:

```text
12,5
1 250.0
1.250,0
```

Korrektes Beispiel für einen numerischen Parameter:

```xml
<Parameter id="PARAM-001" name="FlexuralModulus">
    <NumericValue>12500.0</NumericValue>
    <Unit>MPa</Unit>
    <Evaluation>pass</Evaluation>
</Parameter>
```

#### 3.2.2 JSON

Numerische JSON-Werte müssen als native JSON-Zahlen und nicht als Zeichenketten (Strings) abgebildet werden.

Korrekt:

```json
{
    "value": 12500.0
}
```

Inkorrekt:

```json
{
    "value": "12500.0"
}
```

Textwerte müssen als JSON-Strings abgebildet werden.

Korrekt:

```json
{
    "value": "tight"
}
```

### 3.3 Einheiten

IsyLab verwendet [UCUM](https://ucum.org/ "https://ucum.org/")-Einheitencodes.

Alle quantitativen Werte, die über eine Einheit verfügen, müssen einen gültigen UCUM-Code verwenden. Das Schema überprüft lediglich die lexikalische Form der Einheitscodes. Für eine vollständige UCUM-Validierung ist ein UCUM-fähiger Validator erforderlich.

Qualitative Werte dürfen keine Einheit tragen.

#### 3.3.1 Häufige von IsyLab genutzte UCUM-Einheiten

| Bedeutung                  | UCUM-Code |
| :------------------------- | :-------- |
| Megapascal                 | `MPa`     |
| Millimeter                 | `mm`      |
| Prozent                    | `%`       |
| Minute                     | `min`     |
| Bar                        | `bar`     |
| Gramm pro Kubikzentimeter  | `g/cm3`   |
| Milligramm                 | `mg`      |
| Milligramm pro Kilogramm   | `mg/kg`   |
| Celsius-Temperatur         | `Cel`     |
| Kelvin-Temperaturdifferenz | `K`       |
| Joule pro Gramm            | `J/g`     |
| Liter pro Quadratmeter     | `L/m2`    |
| Pascal                     | `Pa`      |

#### 3.3.2 Qualitative Werte

Qualitative Werte verwenden keine Einheiten.

In XML müssen textuelle qualitative Werte `TextValue` verwenden.

Korrektes XML:

```xml
<Parameter id="PARAM-001" name="WaterTightnessResult">
    <TextValue>tight</TextValue>
    <Evaluation>pass</Evaluation>
</Parameter>
```

Falsches XML:

```xml
<Parameter id="PARAM-001" name="WaterTightnessResult">
    <TextValue>tight</TextValue>
    <Unit>1</Unit>
    <Evaluation>pass</Evaluation>
</Parameter>
```

In JSON werden textuelle qualitative Werte als Strings dargestellt.

Korrektes JSON:

```json
{
    "id": "PARAM-001",
    "name": "WaterTightnessResult",
    "value": "tight",
    "evaluation": "pass"
}
```

Inkorrektes JSON:

```json
{
    "id": "PARAM-001",
    "name": "WaterTightnessResult",
    "value": "tight",
    "unit": "1",
    "evaluation": "pass"
}
```

#### 3.3.3 Dimensionslose numerische Werte

Wenn ein exportierter Parameter eine rein dimensionslose Zahl ist, wie zum Beispiel ein Verhältnis, ein Faktor oder eine einfache Anzahl, gilt dieser weiterhin als quantitativer Wert. Da IsyLab eine Einheit für alle quantitativen Werte und Grenzwerte vorschreibt, muss der offizielle UCUM-Code für dimensionslose Größen verwendet werden. Dieser Code ist die Zeichenkette `"1"`.

Korrektes JSON:

```json
{
    "id": "PARAM-026",
    "name": "ReductionFactor",
    "value": 0.85,
    "unit": "1",
    "evaluation": "pass"
}
```

Korrektes XML:

```xml
<Parameter id="PARAM-026" name="ReductionFactor">
    <NumericValue>0.85</NumericValue>
    <Unit>1</Unit>
    <Evaluation>pass</Evaluation>
</Parameter>
```

### 3.4 Entnahmeentfernung (Stationierung)

`ExtractionDistance` repräsentiert die längsgerichtete Positionskoordinate (Stationierung) der entnommenen Probe. Der Wert `0.0` entspricht dabei dem Zulaufknoten. Die Entfernung muss mit einer gültigen UCUM-Längeneinheit (z. B. `m` oder `cm`) angegeben werden.

Beispiel XML:

```xml
<ExtractionDistance>
    <NumericValue>12.5</NumericValue>
    <Unit>m</Unit>
</ExtractionDistance>
```

Beispiel JSON:

```json
"extractionDistance": {
    "value": 12.5,
    "unit": "m"
}
```

### 3.5 Uhrzeitposition der Entnahme

Das Feld `ExtractionClockPosition` repräsentiert die radiale Entnahmeposition auf dem Rohrumfang. Es handelt sich um _keinen_ Zeitwert.

Das Format verwendet das in der DIN EN 13508-2 definierte 12-Stunden-Uhrzeitsystem für radiale Entnahmepositionen, bei dem 12:00 dem Rohrscheitel entspricht.

Zulässiges Format:

```text
HH:mm
```

Zulässiger Bereich:

```text
01:00 bis 12:59
```

Beispiele:

```text
12:00
03:00
06:00
09:00
12:30
```

Der Wert `12:00` repräsentiert die Ausrichtung im Scheitel (oben im Rohr).

Der Wert `06:00` repräsentiert die Ausrichtung in der Sohle (unten im Rohr).

### 3.6 Regeln für Bezeichner

Das Schema erzwingt eine strikte Formatierung für referenzierende Bezeichner.

#### 3.6.1 Allgemeine Bezeichner (id, name)

Allgemeine Bezeichner müssen zwischen 1 und 128 Zeichen lang sein. Sie müssen mit einem alphanumerischen Zeichen beginnen. Sie dürfen Bindestriche, Unterstriche, Punkte, Doppelpunkte und Leerzeichen enthalten, jedoch sind Leerzeichen als erstes oder letztes Zeichen ausdrücklich unzulässig.

Zulässiges Muster:

```text
[A-Za-z0-9]([A-Za-z0-9_.:\- ]*[A-Za-z0-9_.:\-])?
```

Beispiele:

```text
SPEC-01
Flexural Modulus 1
PARAM-001
```

#### 3.6.2 Mate-Installationskennung (mateId)

Die `mateId` ist strikt auf exakt 7 alphanumerische Zeichen beschränkt. Leerzeichen oder Sonderzeichen sind generell nicht zulässig.

Zulässiges Muster:

```text
[A-Za-z0-9]{7}
```

Beispiele:

```text
00001X1
A1B2C3D
```

## 4. Implementierung

### 4.1 Konformitätsstufen

#### 4.1.1 Stufe 1: Generischer struktureller Parser

Eine Implementierung der Stufe 1 kann:

- Die Struktur des Dokuments analysieren.
- Kopfdaten (Header) lesen.
- Vorgänge lesen.
- Endergebnisse lesen.
- Proben, Prüfungen, Bedingungen und Parameter lesen, sofern vorhanden.
- Erforderliche Strukturfelder validieren.
- Unbekannte `Test`- oder `Parameter`-Einträge basierend auf nicht unterstützten Namen ignorieren bzw. verwerfen.

Eine Implementierung der Stufe 1 muss noch nicht alle CIPP-spezifischen Prüfungssemantiken verarbeiten können.

#### 4.1.2 Stufe 2: Basis-CIPP-Parser

Eine Implementierung der Stufe 2 kann:

- Alles ausführen, was für Stufe 1 erforderlich ist.
- Alle standardisierten Prüfungsnamen (`Test`) in diesem Dokument auswerten.
- Alle standardisierten Parameternamen in diesem Dokument auswerten.
- UCUM-Einheitencodes verarbeiten, die von der Standardprüfmatrix genutzt werden.
- Bekannte Bedingungen und bekannte Parameter in strukturierte, CIPP-spezifische Felder importieren.

#### 4.1.3 Stufe 3: Validierender Parser

Eine Implementierung der Stufe 3 kann:

- Alles ausführen, was für Stufe 2 erforderlich ist.
- Werte hinsichtlich erwarteter Werttypen überprüfen.
- Einheitenkompatibilität (UCUM) bei bekannten Parametern prüfen.
- Grenzwerte gegenüber den definierten Operatoren validieren.
- Optional Parameterbewertungen nachberechnen, sofern ausreichend Informationen zur Verfügung stehen.
- Diskrepanzen zwischen Werten, Grenzwerten, Einheiten und Bewertungen erkennen.

### 4.2 Verhalten bei unbekannten Prüfungen und Parametern

Unbekannte `Test`- oder `Parameter`-Einträge müssen von importierenden Systemen abgewiesen bzw. ignoriert werden.

Diese Regel gilt für unbekannte Werte von:

- XML `<Test name="...">`
- XML `<Parameter name="...">`
- JSON `test.name`
- JSON `parameter.name`

Unbekannte Strukturelemente oder unbekannte JSON-Objekteigenschaften sind nicht Bestandteil von IsyLab und können bei der Schema-Validierung fehlschlagen.

Empfohlenes Verhalten für Importprogramme:

1. Struktur des Dokuments überprüfen.
2. Bekannte Prüfungen und Parameter einlesen.
3. Unbekannte Prüfungen und Parameter abweisen (verwerfen).
4. Den Import der verbleibenden bekannten Daten fortsetzen.
5. Die abgewiesenen Einträge optional zu Diagnosezwecken dokumentieren (im Log erfassen).

### 4.3 Umgang mit leeren Arrays im JSON-Format

Das IsyLab-JSON-Schema erfordert, dass alle Arrays mindestens ein Element enthalten (`"minItems": 1`). Leere JSON-Arrays (z. B. `"conditions": []`) sind strikt unzulässig und führen zu einem Fehler bei der Schemavalidierung.

Beim Exportieren von optionalen Sammlungen, die keine Daten enthalten, muss die Eigenschaft im JSON-Objekt vollständig weggelassen werden, anstatt ein leeres Array zu übergeben.

Exportierende Systeme sollten sicherstellen, dass die verwendeten JSON-Serialisierer so konfiguriert sind, dass sie leere Sammlungen automatisch ignorieren (z. B. durch die Nutzung von Einstellungen wie `NullValueHandling.Ignore` oder durch die entsprechende Konfiguration der Serialisierungsroutinen zum Überspringen leerer Listen).

## 5. Versionierung

Das Basis-Objekt (Root) oder das Wurzelelement trägt die Formatversion.

XML:

```xml
<IsyLab version="1.0">
```

JSON:

```json
{
    "type": "IsyLab",
    "version": "1.0"
}
```

Regeln der Versionierung:

- `1.0` ist das initiierende stabile Release.
- `1.1`, `1.2` und weitere `1.x`-Versionen sind rückwärtskompatibel zu `1.0`.
- `2.0` erzeugt unvereinbare Änderungen ("breaking changes") und ist nicht abwärtskompatibel zu `1.0`.
- Importierende Systeme, die `1.0` unterstützen, können `2.0`-Dokumente ablehnen.
- Importierende Systeme, die `1.0` unterstützen, sollten auch kompatible `1.x`-Dokumente problemlos verarbeiten, sofern die neuen und nicht unterstützten Zusatzdaten problemlos ignoriert werden können.
