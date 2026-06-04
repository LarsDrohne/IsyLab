# IsyLab XML and JSON Mapping Rules

This document defines the official mapping between the XML and JSON representations of IsyLab.

## 1. General principles

The XML and JSON formats carry the same semantic data.

XML is suitable for document-based exchange and validation through XSD.

JSON is suitable for web APIs and validation through JSON Schema.

The JSON representation is not a direct mechanical conversion of XML. It follows JSON naming and array best practices.

## 2. Naming conventions

### 2.1 XML

XML element names use PascalCase.

Examples:

```xml
<GenerationTime>
<ProcedureData>
<FinalResult>
<OverallEvaluation>
```

XML attribute names use camelCase or lower-case identifiers where already established.

Examples:

```xml
<Procedure mateId="00001X1">
<Test id="TEST-001" name="FlexuralModulus">
<Parameter id="PARAM-001" name="FlexuralModulus">
```

### 2.2 JSON

JSON property names use camelCase.

Examples:

```json
{
    "generationTime": "2024-10-26T14:32:00Z",
    "procedureData": {},
    "finalResult": {},
    "overallEvaluation": "pass"
}
```

## 3. Root mapping

| XML                      | JSON                                     |
| :----------------------- | :--------------------------------------- |
| `<IsyLab version="1.0">` | `{ "type": "IsyLab", "version": "1.0" }` |

## 4. Attribute mapping

XML attributes are represented as JSON object properties.

| XML attribute | JSON property |
| :------------ | :------------ |
| `version`     | `version`     |
| `mateId`      | `mateId`      |
| `id`          | `id`          |
| `name`        | `name`        |

Example XML:

```xml
<Test id="TEST-001" name="FlexuralModulus">
```

Example JSON:

```json
{
    "id": "TEST-001",
    "name": "FlexuralModulus"
}
```

## 5. Wrapper element mapping

XML uses wrapper elements for collections.

JSON represents collections directly as arrays.

| XML wrapper     | XML item      | JSON array      |
| :-------------- | :------------ | :-------------- |
| `Procedures`    | `Procedure`   | `procedures`    |
| `Specimens`     | `Specimen`    | `specimens`     |
| `Tests`         | `Test`        | `tests`         |
| `Conditions`    | `Condition`   | `conditions`    |
| `Parameters`    | `Parameter`   | `parameters`    |
| `TestSummaries` | `TestSummary` | `testSummaries` |
| `Documents`     | `Document`    | `documents`     |

Example XML:

```xml
<Parameters>
    <Parameter id="PARAM-001" name="FlexuralModulus">
        <NumericValue>12500.0</NumericValue>
        <Unit>MPa</Unit>
        <Evaluation>pass</Evaluation>
    </Parameter>
</Parameters>
```

Example JSON:

```json
"parameters": [
    {
        "id": "PARAM-001",
        "name": "FlexuralModulus",
        "value": 12500.0,
        "unit": "MPa",
        "evaluation": "pass"
    }
]
```

### 5.1 Allowed values wrapper

The `AllowedValues` wrapper is a special case. It does not contain a single uniform item element. Instead, it contains typed item elements that reflect the value type of each allowed value.

| XML wrapper     | XML items                                 | JSON array      |
| :-------------- | :---------------------------------------- | :-------------- |
| `AllowedValues` | `NumericAllowedValue`, `TextAllowedValue` | `allowedValues` |

In XML, each allowed value is represented by the typed element matching its value type:

- `NumericAllowedValue` for numeric allowed values.
- `TextAllowedValue` for textual allowed values.

In JSON, allowed values are represented directly as native JSON numbers or strings inside the `allowedValues` array.

Example XML:

```xml
<AllowedValues>
    <TextAllowedValue>EP</TextAllowedValue>
    <TextAllowedValue>UP</TextAllowedValue>
    <TextAllowedValue>VE</TextAllowedValue>
</AllowedValues>
```

Example JSON:

```json
"allowedValues": ["EP", "UP", "VE"]
```

## 6. Scalar element mapping

XML scalar child elements map to JSON object properties.

| XML element               | JSON property             |
| :------------------------ | :------------------------ |
| `ExportSoftware`          | `exportSoftware`          |
| `GenerationTime`          | `generationTime`          |
| `Laboratory`              | `laboratory`              |
| `Client`                  | `client`                  |
| `ReportNumber`            | `reportNumber`            |
| `ExtractionDate`          | `extractionDate`          |
| `ExtractionTime`          | `extractionTime`          |
| `ExtractionLocation`      | `extractionLocation`      |
| `ExtractionDistance`      | `extractionDistance`      |
| `ExtractionClockPosition` | `extractionClockPosition` |
| `SampleOrientation`       | `sampleOrientation`       |
| `Type`                    | `type`                    |
| `Name`                    | `name`                    |
| `Standard`                | `standard`                |
| `TestDate`                | `testDate`                |
| `TestTime`                | `testTime`                |
| `NumericValue`            | `value`                   |
| `TextValue`               | `value`                   |
| `Unit`                    | `unit`                    |
| `Limit`                   | `limit`                   |
| `Operator`                | `operator`                |
| `MinNumericValue`         | `minNumericValue`         |
| `MaxNumericValue`         | `maxNumericValue`         |
| `Evaluation`              | `evaluation`              |
| `OverallEvaluation`       | `overallEvaluation`       |
| `PathOrUrl`               | `pathOrUrl`               |

## 7. Numeric value mapping

### 7.1 XML

XML numeric parameter values are represented with `NumericValue`.

Example:

```xml
<Parameter id="PARAM-001" name="FlexuralModulus">
    <NumericValue>12500.0</NumericValue>
    <Unit>MPa</Unit>
    <Evaluation>pass</Evaluation>
</Parameter>
```

### 7.2 JSON

JSON numeric values are represented as native JSON numbers.

Correct:

```json
"value": 12500.0
```

Incorrect:

```json
"value": "12500.0"
```

## 8. Qualitative value mapping

Textual qualitative parameter values are represented as `TextValue` in XML and as strings in JSON.

XML:

```xml
<Parameter id="PARAM-001" name="WaterTightnessResult">
    <TextValue>tight</TextValue>
    <Evaluation>pass</Evaluation>
</Parameter>
```

JSON:

```json
{
    "id": "PARAM-001",
    "name": "WaterTightnessResult",
    "value": "tight",
    "evaluation": "pass"
}
```

Qualitative values do not have a `Unit` element or `unit` property.

## 9. Unit mapping

Units are UCUM unit codes.

XML:

```xml
<Unit>MPa</Unit>
```

JSON:

```json
"unit": "MPa"
```

A unit is required for quantitative parameter values and all condition values.

A unit is omitted for qualitative parameter values.

## 10. Limit mapping

### 10.1 Single-value limit

XML:

```xml
<Limit>
    <Operator>greater_or_equal</Operator>
    <NumericValue>10000.0</NumericValue>
    <Unit>MPa</Unit>
</Limit>
```

JSON:

```json
"limit": {
    "operator": "greater_or_equal",
    "value": 10000.0,
    "unit": "MPa"
}
```

### 10.2 Range limit

XML:

```xml
<Limit>
    <Operator>between</Operator>
    <MinNumericValue>3.0</MinNumericValue>
    <MaxNumericValue>5.0</MaxNumericValue>
    <Unit>mm</Unit>
</Limit>
```

JSON:

```json
"limit": {
    "operator": "between",
    "minNumericValue": 3.0,
    "maxNumericValue": 5.0,
    "unit": "mm"
}
```

### 10.3 One-of limit

XML:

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

JSON:

```json
"limit": {
    "operator": "one_of",
    "allowedValues": ["EP", "UP", "VE"]
}
```

XML allowed values are typed explicitly:

- `NumericAllowedValue`
- `TextAllowedValue`

JSON allowed values use native JSON value types inside the `allowedValues` array.

## 11. Optional field mapping

If an optional XML element is absent, the corresponding JSON property is absent.

XML:

```xml
<Test id="TEST-001" name="WallThickness">
    <Standard>DIN EN ISO 11296-4</Standard>
    <TestDate>2024-05-20</TestDate>
    <Parameters>
        <Parameter id="PARAM-003" name="CompositeThickness">
            <NumericValue>3.5</NumericValue>
            <Unit>mm</Unit>
            <Evaluation>pass</Evaluation>
        </Parameter>
    </Parameters>
</Test>
```

JSON:

```json
{
    "id": "TEST-001",
    "name": "WallThickness",
    "standard": "DIN EN ISO 11296-4",
    "testDate": "2024-05-20",
    "parameters": [
        {
            "id": "PARAM-003",
            "name": "CompositeThickness",
            "value": 3.5,
            "unit": "mm",
            "evaluation": "pass"
        }
    ]
}
```

The absent XML `Conditions` element maps to an absent JSON `conditions` property. The absent XML `TestTime` maps to an absent JSON `testTime`.

## 12. Document mapping

Documents use a wrapper element in XML and are represented directly as an array in JSON.

XML:

```xml
<Documents>
    <Document>
        <PathOrUrl>file.pdf</PathOrUrl>
        <Name>Test Report</Name>
    </Document>
</Documents>
```

JSON:

```json
"documents": [
    {
        "pathOrUrl": "file.pdf",
        "name": "Test Report"
    }
]
```

## 13. Final result only exchange

A procedure can contain a final result without specimens.

XML:

```xml
<Procedure mateId="00001X1">
    <FinalResult>
        <OverallEvaluation>pass</OverallEvaluation>
    </FinalResult>
</Procedure>
```

JSON:

```json
{
    "mateId": "00001X1",
    "finalResult": {
        "overallEvaluation": "pass"
    }
}
```

## 14. Case sensitivity

All element names, attribute names, property names, enumeration values, test names, parameter names, and condition names are case-sensitive.

The value `pass` is valid.

The values `Pass`, `PASS`, and `passed` are invalid.

## 15. Unknown test and parameter names

Unknown tests and parameters are dropped by importers.

Example:

```json
{
    "id": "TEST-999",
    "name": "VendorSpecificTest",
    "standard": "Internal",
    "testDate": "2024-05-20",
    "parameters": [
        {
            "id": "PARAM-999",
            "name": "VendorSpecificParameter",
            "value": 1.0,
            "unit": "MPa",
            "evaluation": "not_evaluated"
        }
    ]
}
```

If `VendorSpecificTest` is not supported by the importer, the importer drops the complete test entry.

If a known test contains an unknown parameter, the importer drops only the unknown parameter.
