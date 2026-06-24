# ConvertFrom-XurrentKnowledgeArticle

## SYNOPSIS
Converts a Xurrent knowledge article CSV row to a Markdown file.

## SYNTAX

```
ConvertFrom-XurrentKnowledgeArticle [-InputObject] <PSObject> [[-Path] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Takes a PSCustomObject in the Xurrent / 4me bulk-import CSV schema (as produced
by Import-Csv or ConvertTo-XurrentKnowledgeArticle) and writes a *KnowledgeArticle.md
file with the correct structure: H1 for Subject, **ID:**, **Service:**,
**Service Instances:**, and **Keywords:** metadata lines, plus
## Description and ## Instructions sections.
Accepts pipeline input for batch processing
of CSV rows.
Invalid filename characters in Subject are replaced with hyphens.

## EXAMPLES

### EXAMPLE 1
```
Import-Csv .\knowledge_articles.csv | ConvertFrom-XurrentKnowledgeArticle -Path .\Articles
```

### EXAMPLE 2
```
$row = [PSCustomObject]@{ Subject = 'VPN Setup'; Description = 'How to...'; Instructions = 'Step 1...'; Keywords = 'vpn' }
ConvertFrom-XurrentKnowledgeArticle -InputObject $row -Path .\Output
```

## PARAMETERS

### -InputObject
A PSCustomObject with ID, Service, Service Instances, Subject, Description,
Instructions, and Keywords properties, matching the Xurrent knowledge article CSV
schema.
Accepts pipeline input.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Path
The folder in which to write the Markdown file.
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



