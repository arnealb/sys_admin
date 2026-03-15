Ja. Hieronder geef ik per oefening zowel het commando als wat elk deel doet.

## 1. Help rond process opzoeken

```powershell
Get-Help process
Get-Help *process*
```

**Uitleg**

* `Get-Help` toont de ingebouwde hulp van PowerShell.
* `process` zonder `Get-` is vaag, dus PowerShell zoekt naar relevante helpitems.
* `*process*` gebruikt wildcards:

  * `*` betekent: eender welke tekst ervoor of erna.
  * zo krijg je alle commands waarin `process` voorkomt.

---

## 2. Voorbeelden van Get-Process bekijken

```powershell
Get-Help Get-Process -Examples
```

**Uitleg**

* `Get-Process` is het command om processen op te vragen.
* `-Examples` toont enkel voorbeelden uit de help, niet de volledige documentatie.

---

## 3. Alle draaiende processen tonen

```powershell
Get-Process
```

**Uitleg**

* `Get-Process` haalt alle actieve processen op.
* Het resultaat is geen platte tekst, maar een lijst van objecten van type `Process`.
* Elk object heeft properties zoals `Id`, `Name`, `WorkingSet`, `Path`, `Threads`, enz.

---

## 4. Eigenschappen van process-objecten bekijken

```powershell
Get-Process | Get-Member
```

**Uitleg**

* `|` is de pipeline: output van links wordt input van rechts.
* `Get-Process` geeft process-objecten.
* `Get-Member` toont welke properties en methods die objecten hebben.
* Zo ontdek je op welke velden je kan filteren, sorteren of selecteren.

---

## 5. Enkel id, naam en pad tonen

```powershell
Get-Process | select Id, Name, Path
```

**Uitleg**

* `select` is alias van `Select-Object`.
* Hiermee kies je welke properties je wil tonen.
* `Id` = proces-id.
* `Name` = procesnaam.
* `Path` = volledig pad naar het uitvoerbare bestand.
* Niet elk proces heeft altijd een bruikbare `Path`, dus sommige kunnen leeg zijn.

---

## 6. Sorteren op geheugenverbruik

```powershell
Get-Process | sort WorkingSet -Descending | select Id, Name, WorkingSet
```

**Uitleg**

* `sort` is alias van `Sort-Object`.
* `WorkingSet` is het geheugen dat momenteel in RAM zit voor dat proces.
* `-Descending` sorteert van groot naar klein.
* Daarna toont `select` enkel de velden die je nodig hebt.

---

## 7. Enkel top 5 tonen

```powershell
Get-Process | sort WorkingSet -Descending | select -First 5 Id, Name, WorkingSet
```

**Uitleg**

* `-First 5` zegt: neem enkel de eerste 5 objecten.
* Omdat je eerst sorteert op `WorkingSet -Descending`, zijn dat de 5 grootste geheugengebruikers.

---

## 8. Alleen processen boven 100 MB

```powershell
Get-Process | where { $_.WorkingSet -gt 100MB } | select Id, Name, WorkingSet
```

**Uitleg**

* `where` is alias van `Where-Object`.
* `{ ... }` is een script block: daar zet je de filterlogica in.
* `$_` betekent: het huidige object in de pipeline.
* `$.WorkingSet` pakt de property `WorkingSet` van dat object.
* `-gt` betekent “greater than”.
* `100MB` is een handige PowerShell-notatie voor 100 megabyte.
* Enkel processen waarvan `WorkingSet` groter is dan 100 MB worden doorgelaten.

---

## 9. Werken met thread count

### 9.1 Eerste proces in variabele steken

```powershell
$proc = Get-Process | select -First 1
```

**Uitleg**

* `$proc` is een variabele.
* `=` wijst de output toe aan die variabele.
* `select -First 1` neemt enkel het eerste proces.
* Nu kan je makkelijker eigenschappen van dat ene object inspecteren.

---

### 9.2 Members van Threads-collectie bekijken

```powershell
Get-Member -InputObject $proc.Threads
```

**Uitleg**

* `$proc.Threads` is de `Threads`-property van dat proces.
* Dat is geen enkel getal, maar een collectie van thread-objecten.
* `-InputObject` geeft het object rechtstreeks aan `Get-Member`, zonder pipeline.
* Zo zie je de members van de collectie zelf.
* De belangrijke property hier is `Count`.

---

### 9.3 Enkel Id van elk proces teruggeven

```powershell
Get-Process | foreach { $_.Id }
```

**Uitleg**

* `foreach` is alias van `ForEach-Object`.
* Het loopt over elk object in de pipeline.
* `$_` is telkens het huidige proces.
* `$.Id` geeft per proces enkel de ID terug.

---

### 9.4 Zelf custom objecten maken

```powershell
Get-Process | foreach {
    [pscustomobject]@{
        Id = $_.Id
        Name = $_.Name
        ThreadCount = $_.Threads.Count
    }
}
```

**Uitleg**

* `[pscustomobject]@{ ... }` maakt een eigen object met zelfgekozen properties.
* `Id = $_.Id` vult de property `Id`.
* `Name = $_.Name` vult de property `Name`.
* `ThreadCount = $_.Threads.Count` neemt het aantal threads.
* Dit is handig omdat je ingewikkelde nested properties omzet naar eenvoudige velden.

---

### 9.5 Sorteren op thread count en top 5 tonen

```powershell
Get-Process | foreach {
    [pscustomobject]@{
        Id = $_.Id
        Name = $_.Name
        ThreadCount = $_.Threads.Count
    }
} | sort ThreadCount -Descending | select -First 5
```

**Uitleg**

* Eerst maak je simpele custom objecten.
* Daarna sorteer je op `ThreadCount`.
* Dan neem je de eerste 5.

---

## 10. Bestanden in C:\Windows die met "win" beginnen

```powershell
Get-ChildItem C:\Windows -File | where { $_.Name.StartsWith("win", [System.StringComparison]::OrdinalIgnoreCase) }
```

**Uitleg**

* `Get-ChildItem` haalt items uit een map op.
* `C:\Windows` is de map.
* `-File` beperkt tot bestanden, geen directories.
* `$.Name` is de bestandsnaam.
* `.StartsWith(...)` is een .NET string-methode.
* `"win"` is de prefix waarop je test.
* `[System.StringComparison]::OrdinalIgnoreCase` maakt de vergelijking case-insensitive.
* Dus `win.ini`, `WinSAT.exe`, `WINDOWS...` tellen allemaal mee.

---

## 11. Bestanden gewijzigd in de laatste 6 maanden

```powershell
$limit = (Get-Date).AddMonths(-6)
Get-ChildItem C:\Windows -File | where { $_.LastWriteTime -ge $limit }
```

**Uitleg**

* `Get-Date` geeft huidige datum/tijd.
* `.AddMonths(-6)` gaat 6 maanden terug.
* Die datum steek je in `$limit`.
* `$.LastWriteTime` is het laatste wijzigingstijdstip van het bestand.
* `-ge` betekent “greater than or equal”.
* Dus je houdt alleen bestanden over die recenter zijn dan `$limit`.

---

## 12. Zelf arrays opbouwen

### 12.1 Met gewone array

```powershell
$files = @()

foreach ($file in Get-ChildItem C:\Windows -File) {
    if ($file.Extension.ToLower() -eq ".exe") {
        $files += $file
    }
}
```

**Uitleg**

* `@()` maakt een lege array.
* `foreach (...) { ... }` loopt over elk bestand.
* `$file.Extension` is de extensie, bv `.exe`.
* `.ToLower()` maakt de vergelijking case-insensitive.
* `-eq` betekent gelijk aan.
* `$files += $file` voegt bestand toe aan de array.
* Nadeel: traag, want gewone arrays worden telkens gekopieerd.

---

### 12.2 Met ArrayList

```powershell
$files = New-Object System.Collections.ArrayList

foreach ($file in Get-ChildItem C:\Windows -File) {
    if ($file.Extension.ToLower() -eq ".exe") {
        $null = $files.Add($file)
    }
}
```

**Uitleg**

* `New-Object System.Collections.ArrayList` maakt een dynamische lijst.
* `.Add($file)` voegt element toe.
* Die `Add` geeft de index terug.
* `$null = ...` onderdrukt die output.
* Dit is efficiënter dan `+=` op arrays.

---

### 12.3 Met for-loop door array lopen

```powershell
for ($i = 0; $i -lt $files.Count; $i++) {
    $files[$i].FullName
}
```

**Uitleg**

* `for (...)` is klassieke index-loop.
* `$i = 0` start bij index 0.
* `-lt` betekent “less than”.
* `$files.Count` is aantal elementen.
* `$i++` verhoogt de teller met 1.
* `$files[$i]` haalt element op index `$i`.
* `.FullName` geeft volledig pad.

---

## 13. Extensions tellen met hashtable

### 13.1 Tellen

```powershell
$extensions = @{}

foreach ($file in Get-ChildItem C:\Windows -File) {
    $ext = $file.Extension.ToLower()
    if ($extensions.ContainsKey($ext)) {
        $extensions[$ext]++
    } else {
        $extensions[$ext] = 1
    }
}
```

**Uitleg**

* `@{}` maakt een lege hashtable.
* Sleutel = extensie, waarde = teller.
* `.ContainsKey($ext)` kijkt of de extensie al bestaat.
* `++` verhoogt teller met 1.
* Anders zet je teller op 1.

---

### 13.2 Mooie output maken

```powershell
$extensions.GetEnumerator() | foreach {
    [pscustomobject]@{
        Extension = $_.Key
        Count = $_.Value
    }
} | sort Count -Descending
```

**Uitleg**

* `.GetEnumerator()` loopt over sleutel/waarde-paren van de hashtable.
* `$.Key` is de extensie.
* `$.Value` is de teller.
* Daarna maak je custom objecten.
* `sort Count -Descending` sorteert op aantal.

---

## 14. Error handling

### 14.1 Gedrag standaard

```powershell
Get-ChildItem A:\NonExistent
Write-Host "dummy text"
```

**Uitleg**

* `Get-ChildItem` op een onbestaand pad geeft fout.
* `Write-Host` schrijft tekst rechtstreeks naar de console.
* Standaard stopt PowerShell niet altijd volledig bij zo’n fout.
* Daardoor zie je vaak dat de volgende lijn toch nog loopt.

---

### 14.2 Stoppen bij fouten

```powershell
$ErrorActionPreference = "Stop"
Get-ChildItem A:\NonExistent
Write-Host "dummy text"
```

**Uitleg**

* `$ErrorActionPreference` bepaalt hoe PowerShell omgaat met fouten.
* `"Stop"` maakt van niet-terminating errors echte stopfouten.
* Daardoor stopt scriptuitvoering wel.

---

### 14.3 Eerst pad testen

```powershell
$path = "A:\NonExistent"

if (Test-Path $path) {
    Get-ChildItem $path
} else {
    Write-Host "Path does not exist: $path"
}
```

**Uitleg**

* `Test-Path` geeft `True` of `False`.
* `if (...) { ... } else { ... }` voert code uit afhankelijk van resultaat.
* Handig om simpele fouten vooraf af te vangen.

---

### 14.4 try/catch gebruiken

```powershell
$path = "A:\NonExistent"

try {
    Get-ChildItem $path
} catch {
    Write-Host "Error while reading path: $path"
    Write-Host $_
}
```

**Uitleg**

* `try { ... }` probeert code uit te voeren.
* `catch { ... }` vangt fout op als het misloopt.
* `$_` in een `catch` bevat de exception/foutinfo.
* Dit is nuttig voor onverwachte fouten, niet enkel ontbrekende paden.

---

## 15. Functie om palindrome te checken

```powershell
function Is-Palindrome {
    param(
        [Parameter(Mandatory=$true)]
        [ValidateNotNullOrEmpty()]
        [string]$Text
    )

    for ($i = 0; $i -lt [math]::Floor($Text.Length / 2); $i++) {
        if ($Text[$i] -ne $Text[$Text.Length - 1 - $i]) {
            return $false
        }
    }

    return $true
}
```

**Uitleg**

* `function Is-Palindrome { ... }` definieert een functie.
* `param(...)` definieert parameters.
* `[string]$Text` zegt dat invoer een string moet zijn.
* `[Parameter(Mandatory=$true)]` maakt parameter verplicht.
* `[ValidateNotNullOrEmpty()]` weigert lege of null string.
* `for (...)` loopt van buiten naar binnen door de string.
* `$Text[$i]` is karakter links.
* `$Text[$Text.Length - 1 - $i]` is overeenkomstig karakter rechts.
* `-ne` betekent “not equal”.
* Zodra ze verschillen: `return $false`.
* Als alles matcht: `return $true`.

### Testen

```powershell
Write-Host "aha -> $(Is-Palindrome 'aha')"
Write-Host "abc -> $(Is-Palindrome 'abc')"
```

**Uitleg**

* `$(...)` voert command substitution uit.
* Resultaat van de functie wordt in de string ingevoegd.

---

## 16. Advanced function met pipeline-input

```powershell
function Is-Palindrome {
    [cmdletbinding()]
    param(
        [Parameter(Mandatory=$true, ValueFromPipeline=$true)]
        [ValidateNotNullOrEmpty()]
        [string]$Text
    )

    process {
        for ($i = 0; $i -lt [math]::Floor($Text.Length / 2); $i++) {
            if ($Text[$i] -ne $Text[$Text.Length - 1 - $i]) {
                return $false
            }
        }
        return $true
    }
}
```

**Uitleg**

* `[cmdletbinding()]` maakt van de functie een advanced function.
* `ValueFromPipeline=$true` laat toe dat strings via pipeline binnenkomen.
* `process { ... }` wordt uitgevoerd voor elk element uit de pipeline.
* Zo kan je doen:

```powershell
"aha","abc","level" | Is-Palindrome
```

* Elke string wordt apart verwerkt.

---

## 17. Modulegebruik

### 17.1 Geladen modules zien

```powershell
Get-Module
```

**Uitleg**

* Toont modules die nu geladen zijn in de huidige sessie.

---

### 17.2 Modulebestand maken

```powershell
Import-Module .\HelperModule.psm1
```

**Uitleg**

* `Import-Module` laadt een module.
* `.\` betekent huidige map.
* `.psm1` is een PowerShell modulebestand.

In die module zet je bv:

```powershell
function Is-Palindrome { ... }
Export-ModuleMember -Function Is-Palindrome
```

**Uitleg**

* `Export-ModuleMember` bepaalt welke functies zichtbaar zijn buiten de module.

---

### 17.3 Manifest maken

```powershell
New-ModuleManifest -Path .\HelperModule.psd1 -RootModule HelperModule.psm1 -Author "Arne" -Description "Helper functions"
```

**Uitleg**

* `New-ModuleManifest` maakt een manifestbestand aan.
* `.psd1` bevat metadata.
* `-RootModule` zegt welk modulebestand erbij hoort.
* `-Author` en `-Description` zijn metadata.

---

## 18. CSV / JSON / web

### 18.1 Dataset downloaden

```powershell
$url = 'https://data.stad.gent/explore/dataset/fietsenstallingen-gent/download/?format=csv&timezone=Europe/Brussels&lang=en&use_labels_for_header=true&csv_separator=%3B'
$response = Invoke-WebRequest -Uri $url

if ($response.StatusCode -ge 200 -and $response.StatusCode -lt 300) {
    [System.IO.File]::WriteAllBytes("dataset.csv", $response.Content)
}
```

**Uitleg**

* `$url` bevat de URL.
* `Invoke-WebRequest` doet een HTTP-request.
* `-Uri` geeft de URL mee.
* Resultaat zit in `$response`.
* `$response.StatusCode` is de HTTP-status.
* `-ge 200` en `-lt 300` betekent successtatus.
* `[System.IO.File]::WriteAllBytes(...)` schrijft bytes naar bestand.
* `dataset.csv` is outputbestand.
* `$response.Content` bevat hier de body.

---

### 18.2 CSV inladen

```powershell
$data = Import-Csv .\dataset.csv -Delimiter ';'
$data | where { $_.Status -ne 'Actief' } | select Street, 'House nr', Status
```

**Uitleg**

* `Import-Csv` leest CSV en maakt objecten.
* `-Delimiter ';'` is nodig omdat Belgische CSV vaak `;` gebruikt.
* `$data` bevat alle rijen.
* `$.Status -ne 'Actief'` filtert alles behalve actieve records.
* `select Street, 'House nr', Status` toont alleen die kolommen.
* Kolomnamen met spaties zet je tussen quotes.

---

### 18.3 Duplicaten wegdoen

```powershell
$data | foreach { "$($_.Street)|$($_.'House nr')|$($_.Status)" } | sort | Get-Unique
```

**Uitleg**

* Hier maak je van elke rij eerst een string.
* Dat is nodig omdat `Get-Unique` best werkt op gesorteerde tekstregels.
* `sort` sorteert eerst.
* `Get-Unique` verwijdert opeenvolgende duplicaten.

---

### 18.4 Groeperen en JSON maken

```powershell
$data | Group-Object Status | ConvertTo-Json -Depth 5
```

**Uitleg**

* `Group-Object Status` groepeert op de property `Status`.
* Dat geeft groep-objecten terug met naam, count en members.
* `ConvertTo-Json` zet dat om naar JSON.
* `-Depth 5` zorgt dat ook diepere geneste objecten nog volledig meegaan.

---

## 19. WMI

### 19.1 Systeeminfo

```powershell
Get-WmiObject Win32_ComputerSystem
Get-WmiObject Win32_OperatingSystem
Get-WmiObject Win32_Processor
```

**Uitleg**

* `Get-WmiObject` leest info via WMI.
* `Win32_ComputerSystem` geeft machine-info.
* `Win32_OperatingSystem` geeft OS-info.
* `Win32_Processor` geeft CPU-info.

---

### 19.2 Geïnstalleerde software

```powershell
Get-WmiObject Win32_Product | select Name, Version
```

**Uitleg**

* `Win32_Product` toont MSI-geïnstalleerde software.
* `select Name, Version` beperkt output.
* Let op: `Win32_Product` is traag en kan side effects hebben op sommige systemen.

---

### 19.3 Netwerkadapters

```powershell
Get-WmiObject Win32_NetworkAdapter | select Name, MACAddress, NetEnabled
```

**Uitleg**

* `Win32_NetworkAdapter` geeft info over netwerkkaarten.
* `MACAddress` = fysiek adres.
* `NetEnabled` = of de adapter actief is.

---

## Active Directory

### 6. Alle AD-objecten tonen

```powershell
Get-ADObject -Filter *
```

**Uitleg**

* `Get-ADObject` haalt algemene AD-objecten op.
* `-Filter *` betekent: geef alles terug.

---

### 7. Domeinobject met alle properties

```powershell
Get-ADObject -Filter "DistinguishedName -eq 'DC=sysadmin,DC=local'" -Properties *
```

**Uitleg**

* `DistinguishedName` is het volledige LDAP-pad.
* `-eq` betekent gelijk aan binnen AD-filtersyntax.
* `-Properties *` vraagt alle properties op, niet enkel de standaardset.

---

### 8. displayName aanpassen

```powershell
$domain = Get-ADObject -Filter "DistinguishedName -eq 'DC=sysadmin,DC=local'" -Properties displayName
$domain.displayName = "My domain"
Set-ADObject -Instance $domain
```

**Uitleg**

* Eerst haal je object op in `$domain`.
* Daarna pas je lokaal property aan.
* `Set-ADObject -Instance $domain` schrijft gewijzigde instantie terug naar AD.

---

### 9. displayName wissen

```powershell
Set-ADObject -Identity $domain.ObjectGUID -Clear displayName
```

**Uitleg**

* `-Identity` identificeert object, hier met GUID.
* `-Clear displayName` leegt dat attribuut.

---

### 10. Administrator ophalen

```powershell
Get-ADUser -Identity Administrator -Properties *
```

**Uitleg**

* `Get-ADUser` is de specifieke cmdlet voor gebruikers.
* `-Identity Administrator` zoekt op SamAccountName of andere identity.
* `-Properties *` haalt alle user-properties op.

---

### 11. Disabled accounts zoeken

```powershell
Search-ADAccount -AccountDisabled
```

**Uitleg**

* `Search-ADAccount` heeft handige ingebouwde filters.
* `-AccountDisabled` zoekt accounts die disabled zijn.

---

### 12. Nieuwe user maken

```powershell
$params = @{
    GivenName = "Arne"
    Surname = "Albrecht"
    Name = "arne"
    SamAccountName = "arne"
    EmployeeNumber = "123456"
    AccountPassword = (ConvertTo-SecureString "SterkW8woord!123" -AsPlainText -Force)
    ChangePasswordAtLogon = $true
    Enabled = $true
}
New-ADUser @params
```

**Uitleg**

* `$params = @{ ... }` maakt een hashtable met parameters.
* `GivenName`, `Surname`, `Name`, `SamAccountName` zijn uservelden.
* `EmployeeNumber` is extra attribuut.
* `ConvertTo-SecureString ...` maakt een secure string van plaintext wachtwoord.
* `-AsPlainText -Force` laat toe een gewone string om te zetten.
* `ChangePasswordAtLogon = $true` dwingt wachtwoordwijziging af.
* `Enabled = $true` activeert account.
* `New-ADUser @params` gebruikt splatting: alle keys/values uit de hashtable worden parameters.

---

### 13. User toevoegen aan Administrators

```powershell
Add-ADGroupMember -Identity "Administrators" -Members "arne"
Get-ADPrincipalGroupMembership -Identity "arne"
```

**Uitleg**

* `Add-ADGroupMember` voegt leden toe aan groep.
* `-Identity` is de groep.
* `-Members` is gebruiker of lijst van gebruikers.
* `Get-ADPrincipalGroupMembership` toont alle groepen van die user.

---

### 14. Leden van Administrators tonen

```powershell
Get-ADGroupMember -Identity "Administrators"
```

**Uitleg**

* `Get-ADGroupMember` haalt alle leden van een AD-groep op.

---

### 15. Users met oud wachtwoord verplichten te wijzigen

```powershell
$limit = (Get-Date).AddDays(-90)

Get-ADUser -Filter * -Properties PasswordLastSet, MemberOf |
    where {
        $_.PasswordLastSet -lt $limit -and
        $_.MemberOf -eq "CN=Guests,CN=Builtin,DC=sysadmin,DC=local"
    } |
    foreach {
        Set-ADUser -Identity $_.SamAccountName -ChangePasswordAtLogon $true
    }
```

**Uitleg**

* `$limit` is datum 90 dagen geleden.
* `Get-ADUser -Filter *` haalt users op.
* `-Properties PasswordLastSet, MemberOf` vraagt extra velden op.
* `$.PasswordLastSet -lt $limit` = wachtwoord ouder dan 90 dagen.
* `-and` combineert voorwaarden.
* `$.MemberOf -eq ...` beperkt tot users in een bepaalde groep.
* `Set-ADUser -ChangePasswordAtLogon $true` forceert wijziging.

---

## Group Policy

### 16. Nieuwe OU maken

```powershell
New-ADOrganizationalUnit -Name "labs"
```

**Uitleg**

* Maakt een nieuwe Organizational Unit met naam `labs`.

---

### 17. User verplaatsen naar OU

```powershell
$user = Get-ADUser -Identity "arne"
Move-ADObject -Identity $user.DistinguishedName -TargetPath "OU=labs,DC=sysadmin,DC=local"
```

**Uitleg**

* Eerst haal je user op.
* `Move-ADObject` verplaatst een AD-object.
* `-Identity` is het object dat je verplaatst.
* `-TargetPath` is de DN van de OU waar het naartoe moet.

---

### 18.1 GPO maken

```powershell
New-GPO -Name "SceenSaverTimeOut" -Comment "Sets screensaver timeout to 900 seconds"
```

**Uitleg**

* `New-GPO` maakt een nieuwe Group Policy Object.
* `-Name` is de naam.
* `-Comment` is beschrijving.

---

### 18.2 Registrywaarde zetten in GPO

```powershell
Set-GPRegistryValue -Name "SceenSaverTimeOut" -Key "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop" -ValueName "ScreenSaveTimeOut" -Type String -Value "900"
```

**Uitleg**

* `Set-GPRegistryValue` zet een registrywaarde in een GPO.
* `-Name` is de GPO-naam.
* `-Key` is registrypad.
* `-ValueName` is de registrywaarde.
* `-Type String` zegt dat het een stringwaarde is.
* `-Value "900"` zet timeout op 900 seconden.

---

### 18.3 GPO linken aan OU

```powershell
New-GPLink -Name "SceenSaverTimeOut" -Target "OU=labs,DC=sysadmin,DC=local"
```

**Uitleg**

* `New-GPLink` koppelt de GPO aan een container.
* `-Target` is hier de OU.
* Daardoor geldt die policy voor objecten in die OU.

---

### 18.4 GPO-report maken

```powershell
Get-GPO -Name "SceenSaverTimeOut" | Get-GPOReport -ReportType Html -Path .\gpo-report.html
```

**Uitleg**

* `Get-GPO` haalt de GPO op.
* Via pipeline gaat die naar `Get-GPOReport`.
* `-ReportType Html` maakt een HTML-report.
* `-Path` zegt waar het bestand opgeslagen wordt.

Als je wilt, maak ik hier nu een tweede versie van als echte studienota: per oefening heel kort, letterlijk klaar om te leren.
