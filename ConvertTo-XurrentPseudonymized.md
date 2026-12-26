# ConvertTo-XurrentPseudonymized

## SYNOPSIS
Replaces the values of selected columns in Xurrent CSV exports with consistent placeholders.

## SYNTAX

```
ConvertTo-XurrentPseudonymized [-Path] <String[]> [-Column <String[]>] [-ColumnType <Hashtable>]
 [-MappingPath <String>] [-OutputPath <String>] [-Delimiter <Char>] [-AllowUnprotectedMapping]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Prepares Xurrent CSV exports for analysis without real names, e-mail addresses or IP
addresses.
Every non-empty value in the selected columns is replaced with a placeholder
such as Person-001, user001@example.invalid, 198.18.0.1 or Text-001.
The same real value
always gets the same placeholder: in every selected column, in every file of the call,
and across calls that use the same mapping file.

The pseudonymized CSV is written to a new file; the original export is not changed.
Column order, the values of all other columns and multi-line quoted fields stay as they
are.
Free text in the other columns is not scanned for personal data.

The mapping (placeholder -> real value) is written to a separate CSV file with the
columns Placeholder, Type and EncryptedValue.
The real values are encrypted with the
Windows Data Protection API (DPAPI): only the Windows account that wrote the mapping can
read it, on the same computer.
Linux and macOS cannot encrypt it, so nothing is written
there unless AllowUnprotectedMapping is set.
An existing mapping file is extended, never
overwritten: its placeholders are reused and new ones continue its numbering.
A
mapping in clear text is read as well and written back encrypted.
Keep the mapping
local and out of any repository; the default
name ends in .mapping.csv, which a single .gitignore pattern covers.
ConvertFrom-XurrentPseudonymized uses the mapping to translate analysis results back.

All files are written as UTF-8 without a byte-order mark (BOM), like the files Xurrent
accepts for import.

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-XurrentPseudonymized -Path .\requests.csv -ColumnType @{ 'Requested by' = 'Name'; 'Requested for' = 'Name' }
```

Writes requests.pseudonymized.csv and pseudonymization.mapping.csv next to requests.csv.

### EXAMPLE 2
```
Get-ChildItem .\Exports -Filter '*.csv' |
    ConvertTo-XurrentPseudonymized -Column 'Organization' -ColumnType @{ 'Primary email' = 'Email'; 'IP address' = 'IP' } -OutputPath .\Pseudonymized\ -MappingPath ..\Local\exports.mapping.csv
```

Pseudonymizes several exports with one shared mapping kept outside the working folder.

### EXAMPLE 3
```
ConvertTo-XurrentPseudonymized -Path .\people.csv -ColumnType @{ Name = 'Name' } -WhatIf
```

Shows which files would be written without writing anything.

## PARAMETERS

### -AllowUnprotectedMapping
Write the mapping with the real values in clear text where it cannot be encrypted (Linux
and macOS).
On Windows the mapping is always encrypted and this switch has no effect.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Column
Names of the columns whose values are replaced, for example 'Requested by'.
Columns
named in ColumnType are included as well.
Column names are matched case-insensitively;
a column that a file does not have is reported as a warning and in MissingColumns.
A
file with none of the columns is skipped: nothing is written for it.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @()
Accept pipeline input: False
Accept wildcard characters: False
```

### -ColumnType
Placeholder type per column, as a hashtable of column name to Name, Email, IP or Text:
Name gives Person-001, Email gives user001@example.invalid, IP gives 198.18.0.1 and Text
gives Text-001.
Columns without an entry use Text.
IP placeholders come from
198.18.0.0/15, which is reserved for benchmarking, so they never match a real address.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @{}
Accept pipeline input: False
Accept wildcard characters: False
```

### -Delimiter
Character that separates the columns in the input files, by default a comma.
Use ';' for
files saved by Excel with German regional settings.
The output uses the same character.

```yaml
Type: Char
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: ,
Accept pipeline input: False
Accept wildcard characters: False
```

### -MappingPath
Mapping file to read and extend.
Defaults to pseudonymization.mapping.csv in the folder
of the first output file.
When the file exists, its entries are kept and new entries are
appended; it is only written when at least one output file is written.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputPath
File or folder for the pseudonymized CSV.
Defaults to <name>.pseudonymized.csv next to
each input file.
A folder (an existing one, or a path ending with a directory separator)
receives <name>.pseudonymized.csv for each input; a file path is only allowed for a
single input file and must differ from it.
Two inputs with the same name cannot go to
one folder in one call.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
One or more CSV export files to pseudonymize.
Accepts pipeline input, including the
output of Get-ChildItem.
Relative paths are resolved against the current location;
missing files are reported as warnings and skipped.
Files that are not UTF-8 and files
named *.pseudonymized.csv (the output of an earlier run) are skipped as well.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases: FullName

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [PSCustomObject] One object per input file with Path, OutputPath, MappingPath, Rows,
### Replaced (number of replaced values), Status, MissingColumns and Reason. Status is
### Pseudonymized, PartlyPseudonymized (written, but MissingColumns were not found, so check
### the file for real values), Skipped (nothing written, see Reason) or NoRows.
## NOTES

## RELATED LINKS



