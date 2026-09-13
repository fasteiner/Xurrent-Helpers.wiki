# Export-XurrentKnowledgeArticle

## SYNOPSIS
Exports Xurrent knowledge articles from Markdown files or objects to a CSV import file.

## SYNTAX

### FromFolder (Default)
```
Export-XurrentKnowledgeArticle -Folder <String> [-Service <String>] [-ServiceInstances <String>]
 [-OutputPath <String>] [-EnvFile <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### FromObjects
```
Export-XurrentKnowledgeArticle -InputObject <Object[]> [-OutputPath <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Accepts either a folder path (scanned recursively for *KnowledgeArticle.md files) or an
array of pre-built article objects (e.g.
the output of ConvertTo-XurrentKnowledgeArticle)
and writes a CSV in the Xurrent / 4me bulk-import format.
The CSV is encoded as
UTF-8 without a byte-order mark (BOM); a BOM makes Xurrent reject the file with
"Illegal quoting in line 1".

When using the Folder parameter set, Subject is read from the first H1 heading,
Description and Instructions from same-named ## sections, Keywords from a
**Keywords:** line, and ID/Service/Service Instances from their metadata lines.
Service and ServiceInstances can be set via parameters or loaded from a .env file
(SERVICE and SERVICE_INSTANCES keys) and are used as fallbacks when the Markdown
file does not provide service metadata.
A warning naming the article's Subject is
written for each article whose effective Service Instances value is empty after
applying the fallback.

When using the InputObject parameter set the objects are exported as-is; Service,
ServiceInstances, and EnvFile parameters are not applicable.

## EXAMPLES

### EXAMPLE 1
```
Export-XurrentKnowledgeArticle -Folder .\ACS -Service 'techwork automator' -ServiceInstances 'techwork automator for ACS'
```

### EXAMPLE 2
```
Export-XurrentKnowledgeArticle -Folder .\TTTech
Loads SERVICE and SERVICE_INSTANCES from .env in the current directory.
```

### EXAMPLE 3
```
Get-ChildItem -Recurse -Filter '*KnowledgeArticle.md' |
    ConvertTo-XurrentKnowledgeArticle -Service 'techwork automator' -ServiceInstances 'ACS' |
    Export-XurrentKnowledgeArticle -OutputPath .\out.csv
Pipes pre-converted article objects directly into the export.
```

### EXAMPLE 4
```
$articles = ConvertTo-XurrentKnowledgeArticle -File .\MyArticleKnowledgeArticle.md -Service 'svc' -ServiceInstances 'inst'
Export-XurrentKnowledgeArticle -InputObject $articles
Passes an object array directly without pipeline.
```

## PARAMETERS

### -EnvFile
Path to a .env file supplying SERVICE and SERVICE_INSTANCES defaults.
Defaults to .env in the current working directory when that file exists.

```yaml
Type: String
Parameter Sets: FromFolder
Aliases:

Required: False
Position: Named
Default value: (Join-Path (Get-Location).Path '.env')
Accept pipeline input: False
Accept wildcard characters: False
```

### -Folder
Path to the folder to scan recursively for *KnowledgeArticle.md files.

```yaml
Type: String
Parameter Sets: FromFolder
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
One or more knowledge article objects (as returned by ConvertTo-XurrentKnowledgeArticle)
to export directly without scanning a folder.
Accepts pipeline input.

```yaml
Type: Object[]
Parameter Sets: FromObjects
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -OutputPath
Full path of the CSV file to write.
When only a directory is supplied (or the
path ends with a directory separator), the default file name
import-knowledge_articles.csv is appended automatically.
Defaults to import-knowledge_articles.csv in the current working directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: (Get-Location).Path
Accept pipeline input: False
Accept wildcard characters: False
```

### -Service
Xurrent service name written to the Service column of every export row.
Defaults to 'techwork automator'.
Can also be supplied via SERVICE= in a .env file.

```yaml
Type: String
Parameter Sets: FromFolder
Aliases:

Required: False
Position: Named
Default value: Techwork automator
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServiceInstances
Xurrent service instance name(s) for the Service Instances column.
Optional - the Xurrent
API does not require a value.
Can be supplied via SERVICE_INSTANCES= in a .env file.
The
value is a fallback for articles without their own **Service Instances:** Markdown
metadata; a warning naming the article's Subject is written for each article whose
effective Service Instances value is empty, because that article will then be visible
to every specialist covered for the service rather than scoped to one instance.

```yaml
Type: String
Parameter Sets: FromFolder
Aliases:

Required: False
Position: Named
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



