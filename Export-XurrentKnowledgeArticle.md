# Export-XurrentKnowledgeArticle

## SYNOPSIS
Exports Xurrent knowledge articles from Markdown files to a CSV import file.

## SYNTAX

```
Export-XurrentKnowledgeArticle [-Folder] <String> [[-Service] <String>] [[-ServiceInstances] <String>]
 [[-OutputPath] <String>] [[-EnvFile] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Scans a folder recursively for *KnowledgeArticle.md files and writes a CSV in the
Xurrent / 4me bulk-import format.
Subject is read from the first H1 heading,
Description and Instructions from same-named ## sections, Keywords from a
**Keywords:** line.
Service and ServiceInstances can be set via parameters or
loaded from a .env file (SERVICE and SERVICE_INSTANCES keys).

## EXAMPLES

### EXAMPLE 1
```
Export-KnowledgeArticle -Folder .\ACS -Service 'techwork automator' -ServiceInstances 'techwork automator for ACS'
```

### EXAMPLE 2
```
Export-KnowledgeArticle -Folder .\TTTech
Loads SERVICE and SERVICE_INSTANCES from .env in the current directory.
```

## PARAMETERS

### -EnvFile
Path to a .env file supplying SERVICE and SERVICE_INSTANCES defaults.
Defaults to .env in the current working directory when that file exists.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: (Join-Path (Get-Location).Path '.env')
Accept pipeline input: False
Accept wildcard characters: False
```

### -Folder
Path to the folder to scan recursively for *KnowledgeArticle.md files.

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

### -OutputPath
Full path of the CSV file to write.
Defaults to import-knowledge_articles.csv in the current working directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: (Join-Path (Get-Location).Path 'import-knowledge_articles.csv')
Accept pipeline input: False
Accept wildcard characters: False
```

### -Service
Xurrent service name written to the Service column of every export row.
Defaults to 'techwork automator'.
Can also be supplied via SERVICE= in a .env file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: Techwork automator
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServiceInstances
Xurrent service instance name(s) for the Service Instances column.
Can be supplied via SERVICE_INSTANCES= in a .env file; prompts interactively if still empty.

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

## NOTES

## RELATED LINKS



