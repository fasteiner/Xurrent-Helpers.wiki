# Import-XurrentKnowledgeArticle

## SYNOPSIS
Imports Xurrent knowledge articles from a CSV export file and writes Markdown files.

## SYNTAX

```
Import-XurrentKnowledgeArticle [-CsvPath] <String> [[-OutputFolder] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Reads a CSV file in the Xurrent / 4me bulk-import format and writes one
*KnowledgeArticle.md file per row to the specified output folder.
Subject becomes
the H1 heading and the filename prefix, Description and Instructions populate their
respective ## sections, and ID/Service/Service Instances/Keywords are written as
metadata lines.
Passes -WhatIf through to ConvertFrom-XurrentKnowledgeArticle for
dry-run support.

## EXAMPLES

### EXAMPLE 1
```
Import-XurrentKnowledgeArticle -CsvPath .\export-knowledge_articles.csv -OutputFolder .\Articles
```

### EXAMPLE 2
```
Import-XurrentKnowledgeArticle -CsvPath .\export.csv
Writes Markdown files to the current working directory.
```

## PARAMETERS

### -CsvPath
Path to the Xurrent knowledge article CSV export file to read.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputFolder
The folder in which to write the Markdown files.
Defaults to the current working directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: (Get-Location).Path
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



