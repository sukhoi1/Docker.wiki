* ls
* ps
* dir
* $host.version or $PSVersionTable.PSVersion
* echo 'text' > tmp.txt (rewrite text)
* echo 'text' >> tmp.txt (append text)
* echo 'text' > tmp.txt (creates a new file if not exists)
* cat file1.txt (output file content)

* curl (?)

# Powershell
### Ctrl + Space - show file/folder hint;

* **Run multiple scripts:** write-output 'This is an interactive container'; write-output 'This is an interactive container'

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

* add-content -path 'c:\windows\system32\drivers\etc\hosts' -value 'port domain'

* get-eventlog -logname application -source mssql* -newest 5 | format-table timewritten,message