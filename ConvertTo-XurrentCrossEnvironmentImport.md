# ConvertTo-XurrentCrossEnvironmentImport

## SYNOPSIS
Prepares Xurrent CSV exports for import into another environment by moving ID into Source ID.

## SYNTAX

### ByTime (Default)
```
ConvertTo-XurrentCrossEnvironmentImport [-LastHours <Double>] [-Folder <String>] [-IdColumn <String>]
 [-SourceIdColumn <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### ByName
```
ConvertTo-XurrentCrossEnvironmentImport [-Path] <String[]> [-Folder <String>] [-IdColumn <String>]
 [-SourceIdColumn <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Prepares Xurrent CSV exports from one environment (e.g.
QA) for import into another
environment (e.g.
Production).
An import row that carries an ID updates the record with that
ID in the target environment.
Moving the value to the Source ID column makes the import
create a new record instead, while the original ID stays traceable.

For every row with a non-empty ID, Source ID is set to the ID and the ID is emptied; the ID
column itself stays in the file.
Rows with an empty ID are left untouched, so a second run
does not wipe the Source ID written by the first.
An existing, different Source ID is
overwritten with a warning.
A file without rows, or without the ID or Source ID column, is
skipped with a warning.

The file is overwritten in place.
Column order and all other values are kept, including
multi-line quoted fields such as the HTML, CSS and JavaScript of UI extension exports.
Every
field is written quoted, as UTF-8 without a byte-order mark (BOM); Xurrent rejects a BOM with
"Illegal quoting in line 1".

Files are selected by name (-Path, also from the pipeline) or by download time (-LastHours,
the default).

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-XurrentCrossEnvironmentImport
Converts every CSV file downloaded to the Downloads folder within the last hour.
```

### EXAMPLE 2
```
ConvertTo-XurrentCrossEnvironmentImport -LastHours 3 -WhatIf
Shows which CSV files of the last three hours would be changed, without writing them.
```

### EXAMPLE 3
```
ConvertTo-XurrentCrossEnvironmentImport -Path slas-1.csv
Converts slas-1.csv in the Downloads folder.
```

### EXAMPLE 4
```
ConvertTo-XurrentCrossEnvironmentImport -Path teams-1.csv, slas-1.csv -Folder .\Exports
Converts two files in the Exports folder below the current directory.
```

### EXAMPLE 5
```
Get-ChildItem -Path .\Exports -Filter '*slas*.csv' | ConvertTo-XurrentCrossEnvironmentImport
Converts the files passed through the pipeline.
```

## PARAMETERS

### -Folder
Folder that relative -Path names are resolved against and that -LastHours scans.
Defaults to
the Downloads folder in the user's home directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: (Join-Path $HOME 'Downloads')
Accept pipeline input: False
Accept wildcard characters: False
```

### -IdColumn
Name of the CSV column holding the record ID that is moved and then emptied.
Defaults to
'ID'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: ID
Accept pipeline input: False
Accept wildcard characters: False
```

### -LastHours
Selects every *.csv file in -Folder whose CreationTime or LastWriteTime lies within the last
N hours.
Defaults to 1.
Applies when -Path is not given.

```yaml
Type: Double
Parameter Sets: ByTime
Aliases:

Required: False
Position: Named
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
One or more CSV files to convert.
Relative names are resolved against -Folder.
Accepts
pipeline input by value and by property name (FullName), so the output of Get-ChildItem can
be piped in.
A name that is not found produces a warning and is skipped.

```yaml
Type: String[]
Parameter Sets: ByName
Aliases: FullName

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -SourceIdColumn
Name of the CSV column that receives the record ID.
Defaults to 'Source ID'.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Source ID
Accept pipeline input: False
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

### One object per processed file with the properties File (full path), Moved (number of moved
### IDs) and Status: Moved, NothingToMove, Skipped, or WhatIf when the file was not written
### because of -WhatIf or a declined -Confirm.
## NOTES

## RELATED LINKS



