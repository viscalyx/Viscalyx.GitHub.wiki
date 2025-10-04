## SYNOPSIS
Downloads GitHub release assets to a specified path.

## SYNTAX

### ByInputObject (Default)
```
Save-GitHubReleaseAsset -InputObject <PSObject[]> -Path <String> [-AssetName <String>] [-MaxRetries <Int32>]
 [-FileHash <Object>] [-Overwrite] [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### ByUri
```
Save-GitHubReleaseAsset -Path <String> [-AssetName <String>] -Uri <Uri> [-MaxRetries <Int32>]
 [-FileHash <Object>] [-Overwrite] [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
The Save-GitHubReleaseAsset command downloads GitHub release assets
to a specified local path.
It can process multiple assets passed through
the pipeline from Get-GitHubReleaseAsset and supports filtering by asset name.
The command displays a progress bar during download to provide visual feedback
to the user about the download status.

The command can be used in two ways:
1.
By piping GitHub release asset objects from Get-GitHubReleaseAsset
2.
By directly specifying the download URI for an asset

## EXAMPLES

### EXAMPLE 1
```
$inputObject = Get-GitHubReleaseAsset -Owner 'PowerShell' -Repository 'PowerShell' -Tag 'v7.3.0' ; Save-GitHubReleaseAsset  -InputObject $inputObject -Path 'C:\Downloads'
```

Downloads all assets from PowerShell v7.3.0 release to the C:\Downloads directory.

### EXAMPLE 2
```
$inputObject = Get-GitHubReleaseAsset -Owner 'PowerShell' -Repository 'PowerShell' -Tag 'v7.3.0' ; Save-GitHubReleaseAsset -InputObject $inputObject -Path 'C:\Downloads' -AssetName '*win-x64*'
```

Downloads only the Windows x64 assets from PowerShell v7.3.0 release to the C:\Downloads directory.

### EXAMPLE 3
```
Save-GitHubReleaseAsset -Uri 'https://github.com/PowerShell/PowerShell/releases/download/v7.3.0/PowerShell-7.3.0-win-x64.msi' -Path 'C:\Downloads'
```

Downloads a specific PowerShell 7.3.0 MSI directly using its URI to the C:\Downloads directory.

### EXAMPLE 4
```
Save-GitHubReleaseAsset -Uri 'https://github.com/PowerShell/PowerShell/releases/download/v7.3.0/PowerShell-7.3.0-win-x64.msi' -Path 'C:\Downloads' -AssetName 'custom-name.msi'
```

Downloads a specific PowerShell MSI and saves it as 'custom-name.msi' in the C:\Downloads directory.

### EXAMPLE 5
```
Save-GitHubReleaseAsset -Uri 'https://github.com/PowerShell/PowerShell/releases/download/v7.3.0/PowerShell-7.3.0-win-x64.msi' -Path 'C:\Downloads' -FileHash 'A1B2C3D4E5F6...'
```

Downloads a PowerShell MSI and verifies its SHA256 hash matches the expected value.
If the hash doesn't match, the downloaded file is deleted and an error is written.

### EXAMPLE 6
```
$fileHashes = @{ 'PowerShell-7.3.0-win-x64.msi' = 'A1B2C3D4E5F6...'; 'PowerShell-7.3.0-win-x86.msi' = 'F6E5D4C3B2A1...' }
$inputObject = Get-GitHubReleaseAsset -Owner 'PowerShell' -Repository 'PowerShell' -Tag 'v7.3.0' ; Save-GitHubReleaseAsset -InputObject $inputObject -Path 'C:\Downloads' -AssetName '*win*.msi' -FileHash $fileHashes
```

Downloads multiple PowerShell MSI files and verifies each file's SHA256 hash against the corresponding value in the hashtable.
Files with mismatched hashes are deleted and errors are written.

### EXAMPLE 7
```
$inputObject = Get-GitHubReleaseAsset -Owner 'PowerShell' -Repository 'PowerShell' -Tag 'v7.3.0' ; Save-GitHubReleaseAsset -InputObject $inputObject -Path 'C:\Downloads' -Overwrite
```

Downloads all assets from PowerShell v7.3.0 release to the C:\Downloads directory, overwriting any existing files.

## PARAMETERS

### -AssetName
Specifies a filter to download only assets that match the given name pattern.
Wildcard characters are supported.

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

### -FileHash
Specifies the expected SHA256 file hash for verification.
Can be either:
- A hashtable containing expected SHA256 file hashes keyed by asset names (for multiple files)
- A string containing the expected SHA256 hash (for single file downloads)
After each successful download, the actual file hash is computed and compared to
the expected hash.
If they differ, the downloaded file is deleted and an error
is written.
This parameter enables file integrity validation during the download
process.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Suppresses all confirmation prompts and performs the operation without asking for
user confirmation.
This is useful for automation scenarios where user interaction
is not possible or desired.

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

### -InputObject
Specifies the GitHub release asset objects to download.
These objects
are typically passed through the pipeline from Get-GitHubReleaseAsset.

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

### -MaxRetries
Specifies the maximum number of retry attempts for failed downloads due to
transient network issues.
The default value is 3.
Each retry uses exponential
backoff (2^attempt seconds) before attempting the download again.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 3
Accept pipeline input: False
Accept wildcard characters: False
```

### -Overwrite
Forces the download even if the file already exists at the specified output path.
Without this parameter, the command will skip downloading files that already exist.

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

### -Path
Specifies the local path where the assets will be downloaded.
If the
path doesn't exist, it will be created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Uri
Specifies the direct URI to a GitHub release asset to download.
This parameter
cannot be used together with InputObject.

```yaml
Type: Uri
Parameter Sets: ByUri
Aliases:

Required: True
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

### System.Management.Automation.PSObject
### Accepts GitHub release asset objects with 'name' and 'browser_download_url' properties.
## OUTPUTS

### None
### This command does not generate output.
## NOTES

## RELATED LINKS




