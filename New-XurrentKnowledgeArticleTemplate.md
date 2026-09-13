# New-XurrentKnowledgeArticleTemplate

## SYNOPSIS
Creates a Markdown template file for a Xurrent knowledge article.

## SYNTAX

```
New-XurrentKnowledgeArticleTemplate [-Name] <String> [[-Path] <String>] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Writes a *KnowledgeArticle.md template to the specified folder with the correct
structure expected by ConvertTo-XurrentKnowledgeArticle: an H1 heading for the
Subject, empty **ID:**, **Service:**, and **Service Instances:** metadata lines
(left blank so the ConvertTo fallbacks still apply), a **Keywords:** line, and
## Description and ## Instructions sections.

## EXAMPLES

### EXAMPLE 1
```
New-XurrentKnowledgeArticleTemplate -Name 'HowToResetPassword'
Creates HowToResetPasswordKnowledgeArticle.md in the current directory.
```

### EXAMPLE 2
```
New-XurrentKnowledgeArticleTemplate -Name 'VPN Setup' -Path C:\Articles
Creates 'VPN SetupKnowledgeArticle.md' in C:\Articles.
```

## PARAMETERS

### -Name
The name of the knowledge article, used as the H1 heading and filename prefix.
The file is written as <Name>KnowledgeArticle.md.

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

### -Path
The folder in which to create the template file.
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



