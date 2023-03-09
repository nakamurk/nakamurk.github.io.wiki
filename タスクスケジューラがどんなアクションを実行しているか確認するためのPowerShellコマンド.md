<pre>
> Get-ScheduledTask | foreach {Write-Host $_.TaskName","$_.Actions.execute}

...
OneDrive Reporting Task-S-1-5-21-275241518-3828810291-2549641936-1001 , %localappdata%\Microsoft\OneDrive\OneDriveStandaloneUpdater.exe
OneDrive Standalone Update Task-S-1-5-21-275241518-3828810291-2549641936-1001 , %localappdata%\Microsoft\OneDrive\OneDriveStandaloneUpdater.exe
...
</pre>

#Tips #PowerShell #Taskscheduler #ワンライナー