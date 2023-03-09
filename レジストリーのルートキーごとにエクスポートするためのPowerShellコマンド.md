<pre>
$RootKey = @('HKLM', 'HKCU', 'HKCR', 'HKU', 'HKCC')
$Dir = 'Reg_' + $(Get-Date -Format "yyyyMMdd_hhmmss")
mkdir $Dir
foreach ($key in $RootKey) {
  echo $key;
  date | ft DateTime -HideTableHeaders;
  reg export $key $Dir'\'$key'.dat';
  date | ft DateTime -HideTableHeaders;
}
</pre>

#Tips #Registory