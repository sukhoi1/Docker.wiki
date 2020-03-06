* Set-ExecutionPolicy RemoteSigned
* & ".\build.ps1"
* `[Environment]::MachineName`
* ls C:\data
* echo ' * Additional * ' >> c:\data\file2.txt
* echo ' * New * ' > c:\data\file3.txt


> $file = ""
>
> Get-content $file
>
> [xml]$config = Get-Content $file
>
> $config.configuration.connectionStrings.add | where {$_.name -eq 'DefaultConnection'}`
>