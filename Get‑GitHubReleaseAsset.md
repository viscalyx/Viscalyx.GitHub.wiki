## SYNOPSIS
Gets metadata for a specific asset from a GitHub repository release.

## SYNTAX

### ByRepository (Default)
```
Get-GitHubReleaseAsset -OwnerName <String> -RepositoryName <String> [-Latest] [-IncludePrerelease]
 [-IncludeDraft] [-Token <SecureString>] [-AssetName <String>] 
 [<CommonParameters>]
```

### ByInputObject
```
Get-GitHubReleaseAsset -InputObject <PSObject[]> [-AssetName <String>] 
 [<CommonParameters>]
```

## DESCRIPTION
This command retrieves metadata information about assets from releases of
a GitHub repository.

You can use the Latest parameter to specifically target the latest release,
and the IncludePrerelease parameter to include prerelease versions when
determining the latest release.
The IncludeDraft parameter allows including
draft releases in the results.

The command returns metadata including the asset name, size, download URL,
release version, and other relevant information for matching assets.

This command can either fetch releases directly from GitHub or accept
pre-fetched release objects through the InputObject parameter.

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubReleaseAsset -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -AssetName 'PowerShell-*-win-x64.msi'
```

This example retrieves metadata for the Windows x64 MSI installer asset from the latest
full release of the PowerShell/PowerShell repository.

### EXAMPLE 2
```
Get-GitHubReleaseAsset -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -AssetName 'PowerShell-*-win-x64.msi' -IncludePrerelease
```

This example retrieves metadata for the Windows x64 MSI installer asset from the latest
release (including prereleases) of the PowerShell/PowerShell repository.

### EXAMPLE 3
```
Get-GitHubReleaseAsset -OwnerName 'Microsoft' -RepositoryName 'WSL' -AssetName '*.x64' -Token 'ghp_1234567890abcdef'
```

This example retrieves metadata for the AppX bundle asset from the latest release of the
Microsoft/WSL repository using a GitHub personal access token for authentication.

### EXAMPLE 4
```
Get-GitHubReleaseAsset -OwnerName 'PowerShell' -RepositoryName 'PowerShell' -IncludePrerelease -IncludeDraft
```

This example retrieves metadata for all assets from all releases, including prereleases and drafts,
of the PowerShell/PowerShell repository.

### EXAMPLE 5
```
Get-GitHubRelease -OwnerName 'PowerShell' -RepositoryName 'PowerShell' | Get-GitHubReleaseAsset -AssetName 'PowerShell-*-win-x64.msi'
```

This example pipes releases from Get-GitHubRelease and retrieves metadata for the Windows x64 MSI installer assets.

## PARAMETERS

### -AssetName
The name of the asset to retrieve metadata for.
You can use wildcards to match the asset name.
If not specified, all assets from the matching release will be returned.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeDraft
If specified, draft releases will be included in the release results.

```yaml
Type: SwitchParameter
Parameter Sets: ByRepository
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludePrerelease
If specified, prerelease versions will be included in the release results.

```yaml
Type: SwitchParameter
Parameter Sets: ByRepository
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
One or more release objects from GitHub.
These objects should be the output
from Get-GitHubRelease.
This parameter enables piping releases directly into
this command.

```yaml
Type: PSObject[]
Parameter Sets: ByInputObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Latest
If specified, only returns assets from the latest release based on semantic
versioning.

```yaml
Type: SwitchParameter
Parameter Sets: ByRepository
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
Parameter Sets: ByRepository
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RepositoryName
The name of the repository.

```yaml
Type: String
Parameter Sets: ByRepository
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Token
The GitHub personal access token to use for authentication.
If not specified, the command will use anonymous access which has rate limits.

```yaml
Type: SecureString
Parameter Sets: ByRepository
Aliases:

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

### System.Management.Automation.PSObject
## NOTES
This command requires internet connectivity to access the GitHub API when using the ByRepository parameter set.
GitHub API rate limits may apply for unauthenticated requests.

## RELATED LINKS




