# ConvertTo-XurrentKnowledgeArticle

## SYNOPSIS
Converts a Markdown knowledge article file to a Xurrent import object.

## SYNTAX

```
ConvertTo-XurrentKnowledgeArticle [-File] <Object> [-Service] <String> [[-ServiceInstances] <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Reads a *KnowledgeArticle.md file and extracts the Subject (first H1 heading),
Description (## Description section), Instructions (## Instructions section),
Keywords (**Keywords:** line), ID (**ID:** line), Service (**Service:** line),
and Service Instances (**Service Instances:** line) into a PSCustomObject formatted
for the Xurrent / 4me bulk-import CSV schema.
Service metadata from the Markdown
prelude is used first; the Service and ServiceInstances parameters are fallbacks.

## EXAMPLES

### EXAMPLE 1
```
Get-Item .\MyAppKnowledgeArticle.md | ConvertTo-XurrentKnowledgeArticle -Service 'techwork automator' -ServiceInstances 'techwork automator for ACS'
```

### EXAMPLE 2
```
Get-ChildItem -Recurse -Filter '*KnowledgeArticle.md' | ConvertTo-XurrentKnowledgeArticle -Service 'my svc' -ServiceInstances 'my inst'
```

## PARAMETERS

### -File
The input file to convert.
Supports FileInfo, path strings, and objects that
expose a FullName or Path property.
Accepts pipeline input.

```yaml
Type: Object
Parameter Sets: (All)
Aliases: FullName, Path, PSPath

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Service
The Xurrent service name to write to the Service column of the import row.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServiceInstances
The Xurrent service instance name(s) for the Service Instances column.
Optional - the Xurrent API does not require a value.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Management.Automation.PSObject
## NOTES

## RELATED LINKS



