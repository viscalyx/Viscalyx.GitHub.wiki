## SYNOPSIS
Gets releases from a GitHub repository.

## SYNTAX

```
Get-GitHubRelease [-OwnerName] <String> [-RepositoryName] <String> [-Latest] [-IncludePrerelease]
 [-IncludeDraft] [[-Token] <SecureString>] [<CommonParameters>]
```

## DESCRIPTION
Gets releases from a GitHub repository.
By default, it returns all non-prerelease
and non-draft releases.
Use the Latest parameter to return only the most
recent release.
Use the IncludePrerelease parameter to include prerelease
versions, and the IncludeDraft parameter to include draft releases in the
results.

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubRelease -OwnerName 'PowerShell' -RepositoryName 'PowerShell'
```

Gets all non-prerelease, non-draft releases from the PowerShell/PowerShell repository.

### EXAMPLE 2
```
Get-GitHubRelease -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -Latest
```

Gets the latest non-prerelease, non-draft release from the PowerShell/PowerShell repository.

### EXAMPLE 3
```
Get-GitHubRelease -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -IncludePrerelease
```

Gets all releases including prereleases (but excluding drafts) from the PowerShell/PowerShell repository.

### EXAMPLE 4
```
Get-GitHubRelease -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -IncludePrerelease -IncludeDraft
```

Gets all releases including prereleases and drafts from the PowerShell/PowerShell repository.

## PARAMETERS

### -IncludeDraft
If specified, draft releases will be included in the results.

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

### -IncludePrerelease
If specified, prerelease versions will be included in the results.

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

### -Latest
If specified, only returns the most recent release that matches other filter
criteria.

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

### -OwnerName
The name of the repository owner.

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

### -RepositoryName
The name of the repository.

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

### -Token
The GitHub personal access token to use for authentication.
If not specified,
the function will use anonymous access which has rate limits.

```yaml
Type: SecureString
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

## NOTES
For more information about GitHub releases, see the GitHub REST API documentation:
https://docs.github.com/en/rest/releases/releases

## RELATED LINKS




