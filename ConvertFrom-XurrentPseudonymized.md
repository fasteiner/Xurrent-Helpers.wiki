# ConvertFrom-XurrentPseudonymized

## SYNOPSIS
Replaces placeholders from ConvertTo-XurrentPseudonymized with the real values again.

## SYNTAX

### Path
```
ConvertFrom-XurrentPseudonymized [-Path] <String[]> -MappingPath <String> [-OutputPath <String>]
 [-Delimiter <Char>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Text
```
ConvertFrom-XurrentPseudonymized -Text <String[]> -MappingPath <String> 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Translates analysis results back to real names, e-mail addresses and IP addresses.
Every
placeholder listed in the mapping file written by ConvertTo-XurrentPseudonymized (such as
Person-001 or user001@example.invalid) is replaced with its real value, wherever it
appears in the text: also inside sentences, lists or other columns.
A placeholder only
matches as a whole, so Person-001 is not replaced inside Person-0010 and 198.18.0.1 not
inside 198.18.0.10.
Text that is not in the mapping stays unchanged.

Files are written to a new file; the input is not changed.
CSV files (.csv) are restored
field by field, so real values with commas, quotes or line breaks keep the CSV valid and
a pseudonymized export restores to the original values.
Other files (Markdown, text,
JSON) are restored as plain text with their line endings unchanged.
All files are
written as UTF-8 without a byte-order mark (BOM).

With -Text, the restored strings are returned instead of writing a file.

## EXAMPLES

### EXAMPLE 1
```
ConvertFrom-XurrentPseudonymized -Path .\requests.pseudonymized.csv -MappingPath .\pseudonymization.mapping.csv
```

Writes requests.restored.csv with the real values.

### EXAMPLE 2
```
Get-Content .\analysis.md | ConvertFrom-XurrentPseudonymized -MappingPath .\pseudonymization.mapping.csv
```

Returns the lines of an analysis result with the real names.

### EXAMPLE 3
```
Get-ChildItem .\Results -Filter '*.csv' |
    ConvertFrom-XurrentPseudonymized -MappingPath ..\Local\exports.mapping.csv -OutputPath .\Restored\ -WhatIf
```

Shows which restored files would be written without writing anything.

No DefaultParameterSetName: with one, piped strings are bound to the default set (Path)
and fail, instead of choosing the Text set.

## PARAMETERS

### -Delimiter
Character that separates the columns in CSV files, by default a comma.
Use the one the
file was pseudonymized with.
The restored file uses the same character.

```yaml
Type: Char
Parameter Sets: Path
Aliases:

Required: False
Position: Named
Default value: ,
Accept pipeline input: False
Accept wildcard characters: False
```

### -MappingPath
Mapping file written by ConvertTo-XurrentPseudonymized.
It must exist; it is only read,
never changed.
An encrypted mapping can only be read by the Windows account that wrote
it, on the same computer; otherwise the cmdlet stops without restoring anything.
A mapping in clear text can be read everywhere.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputPath
File or folder for the restored file.
Defaults to the input name with .pseudonymized
replaced by .restored (otherwise .restored is inserted before the extension), next to
each input file.
A folder (an existing one, or a path ending with a directory separator)
receives that name for each input; a file path is only allowed for a single input file.

```yaml
Type: String
Parameter Sets: Path
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
One or more files to restore.
Accepts the output of Get-ChildItem from the pipeline.
Relative paths are resolved against the current location; missing files are reported
as warnings and skipped.
Files that are not UTF-8 are skipped as well.

```yaml
Type: String[]
Parameter Sets: Path
Aliases: FullName

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Text
One or more strings to restore, for example an analysis result or the lines read with
Get-Content.
Accepts pipeline input; the restored strings are returned.

```yaml
Type: String[]
Parameter Sets: Text
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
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

### [PSCustomObject] With -Path, one object per file with Path, OutputPath, Replaced (number
### of replaced placeholders), Status (Restored or Skipped) and Reason (why it was skipped).
### [string] With -Text, the restored strings.
## NOTES

## RELATED LINKS



