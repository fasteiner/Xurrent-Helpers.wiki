# New-XurrentKnowledgeArticleCsvExample

## SYNOPSIS
Creates an example CSV file in the Xurrent knowledge article import format.

## SYNTAX

```
New-XurrentKnowledgeArticleCsvExample [[-OutputPath] <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Writes a CSV file with all columns required by the Xurrent / 4me bulk-import schema
for knowledge articles, pre-filled with one illustrative example row.
Use it as a
reference or starting point before populating real data via Export-KnowledgeArticle.
The CSV is encoded as UTF-8 without a byte-order mark (BOM); a BOM makes Xurrent
reject the file with "Illegal quoting in line 1".

## EXAMPLES

### EXAMPLE 1
```
New-KnowledgeArticleCsvExample
Creates example-knowledge_articles.csv in the current directory.
```

### EXAMPLE 2
```
New-KnowledgeArticleCsvExample -OutputPath C:\Temp\example.csv
Creates the example CSV at the specified path.
```

## PARAMETERS

### -OutputPath
Full path of the CSV file to write.
Defaults to example-knowledge_articles.csv in the current working directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Join-Path (Get-Location).Path 'example-knowledge_articles.csv')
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

### System.IO.FileInfo
## NOTES

## RELATED LINKS



