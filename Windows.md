# Documentatie – Datacenter Technologies (Windows Server / Hyper-V)

VMware-labo: zie [README.md](README.md).

## Inhoud

- [Server- en loginoverzicht](#server--en-loginoverzicht)
- [Hyper-V A – Windows Server 2022 + Hyper-V installatie](#hyper-v-a--windows-server-2022--hyper-v-installatie)
- [Hyper-V B – Management netwerk](#hyper-v-b--management-netwerk)
- [Hyper-V C – Virtuele machines](#hyper-v-c--virtuele-machines)
- [Hyper-V D – Domain controller en domein](#hyper-v-d--domain-controller-en-domein)

---

## Server- en loginoverzicht

| Machine | Type | IP | Account | Password |
|---------|------|----|---------|----------|
| HV-01 | Fysiek (server 1) | 192.168.1.10 | `Administrator` | `dfghdfgh1&` |
| HV-02 | Fysiek (server 2) | 192.168.1.11 | `Administrator` | `dfghdfgh1&` |
| DC-01 | VM (Server 2022) | 192.168.1.20 | `Administrator` | `dfghdfgh1&` |
| CL-01 | VM (Windows 11) | 192.168.1.21 | `Student` | `dfghdfgh1&` |

| Domein | Waarde |
|--------|--------|
| Domeinnaam | `groep1.local` |
| NetBIOS | `GROEP1` |
| Domein-admin | `GROEP1\Administrator` / `dfghdfgh1&` |
| DSRM-wachtwoord | `dfghdfgh1&` |

---

## Hyper-V A – Windows Server 2022 + Hyper-V installatie

### Doel

Windows Server 2022 met de Hyper-V- en Failover Clustering-rol installeren op beide fysieke servers.

### Stappen (per server, via iDRAC virtual console)

1. **RAID** nakijken via **Ctrl+R** of **F10** (Lifecycle Controller → Device Settings → RAID).
   - De oude ESXi-partities kan je ook verwijderen in de Windows-setup: **Custom** → alle partities **Delete** → *Unallocated Space* → **Next**. Dat wist alleen de data, niet de RAID-config.
   - Ziet de setup meerdere disks, dan klopt de RAID-config niet.
2. **Windows Server 2022** installeren: **Datacenter (Desktop Experience)** → **Custom**.
3. **Naam** wijzigen: Server Manager → Local Server → computernaam → **Change…** → `HV-01` / `HV-02` → herstart.
4. **Tijdzone** op **(UTC+01:00) Brussels** zetten (stond standaard op Pacific).
5. **Windows Updates**: Settings → Windows Update → Check for updates, herhalen tot alles erop staat.
6. **Rollen** installeren: Manage → Add Roles and Features
   - **Hyper-V** → Add Features
   - Features: **Failover Clustering** → Add Features
   - Virtual Switches: niets aanvinken (komt in deel C)
   - Migration: uit laten, Default Stores: standaard laten
   - *Restart automatically* → **Install**

Via PowerShell:

```powershell
Rename-Computer -NewName "HV-01" -Restart
Install-WindowsFeature -Name Hyper-V, Failover-Clustering -IncludeManagementTools -Restart
```

Controle:

```powershell
Get-WindowsFeature Hyper-V, Failover-Clustering   # beide Installed
```

### Problemen

**Probleem 1: Hyper-V niet aan te vinken (grijs)**
- **Oorzaak:** de wizard was de lijst met rollen nog aan het laden.
- **Oplossing:** even wachten, daarna kon het wel.

**Probleem 2: Hyper-V-installatie bleef > 30 min op 13 % hangen**
- **Oorzaak:** Windows Update draaide op de achtergrond. De rolinstallatie moet daarop wachten.
- **Oplossing:** reboot, Windows Update stoppen en pauzeren, daarna de rollen installeren:

```powershell
Stop-Service wuauserv -Force
Stop-Service TrustedInstaller -Force
Stop-Process -Name TiWorker -Force -ErrorAction SilentlyContinue
```

Settings → Windows Update → **Pause updates** (1 week) → reboot → rollen installeren. Voortgang van een update volgen:

```powershell
Get-Content C:\Windows\Logs\CBS\CBS.log -Tail 5 -Wait
```

> Nooit uitzetten tijdens *Getting Windows ready* / *Working on updates*.

**Probleem 3: iDRAC-console typte QWERTY terwijl Windows op Belgisch (AZERTY) stond**
- **Oorzaak:** de iDRAC-console stuurt de toetsen door als US-toetsenbord.
- **Oplossing:** US-toetsenbord toegevoegd op de server (Settings → Time & Language → Language). Met **Win + Spatie** **US** kiezen bij iDRAC en **Belgisch** bij RDP. Je typt gewoon verder op AZERTY.

---

## Hyper-V B – Management netwerk

### Doel

Een eigen management-netwerk met internettoegang voor beide servers, via een Cisco-router met PAT.

### Configuratie

Router R1 en switch: dezelfde config als bij VMware ([README – Les 2](README.md#les-2--router-instellen) en [Les 4](README.md#les-4--esx-networking-vswitch--vlans)).

| Onderdeel | Waarde |
|-----------|--------|
| WAN (Fa0/0) | DHCP van het EhB-netwerk |
| LAN (Fa0/1) | `192.168.1.1/24` |
| NAT | PAT (`overload`) op Fa0/0 |
| Switch | Cisco WS-C3750G-24TS (gigabit) |
| HV-01 | `192.168.1.10` – Embedded NIC 1 (Gi1/0/4) |
| HV-02 | `192.168.1.11` – Embedded NIC 1 (Gi1/0/3) |
| DNS | `8.8.8.8`, `8.8.4.4` |

### Vast IP instellen

Server Manager → Local Server → klik op **Embedded NIC 1** → rechtsklik adapter → Properties → **IPv4**.

```powershell
New-NetIPAddress -InterfaceAlias "Embedded NIC 1" -IPAddress 192.168.1.10 -PrefixLength 24 -DefaultGateway 192.168.1.1
Set-DnsClientServerAddress -InterfaceAlias "Embedded NIC 1" -ServerAddresses 8.8.8.8,8.8.4.4
```

### Testen

```powershell
ping 192.168.1.1
ping 8.8.8.8
nslookup google.com
```

Op R1:

```
show ip nat translations
```

### Problemen

**Probleem 1: geen internet op de servers**
- **Oorzaak:** de router geeft geen DHCP op het LAN. Windows kreeg een `169.254.x.x`-adres (bij ESXi was het IP vast ingesteld).
- **Oplossing:** vast IP + gateway + DNS ingesteld op Embedded NIC 1.

> Embedded NIC 2 en SLOT 1 Port 2 hangen aan de trunkpoorten (VLAN 10–40) en krijgen dus geen management-verkeer.

---

## Hyper-V C – Virtuele machines

### Doel

Een server-VM (Windows Server 2022) via de GUI en een client-VM (Windows 11) via PowerShell, op de local storage, met internet via ons subnet.

### IP-plan VM's

| VM | OS | IP | Gateway | DNS (voor deel D) |
|----|----|----|---------|-------------------|
| DC-01 (eerst `SRV-DC01`) | Windows Server 2022 | `192.168.1.20` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |
| CL-01 | Windows 11 Pro | `192.168.1.21` | `192.168.1.1` | `8.8.8.8`, `8.8.4.4` |

### Stap 1: External vSwitch (per host)

> Via de iDRAC-console doen, niet via RDP: het netwerk valt even weg.

Hyper-V Manager → **Virtual Switch Manager** → **New → External**
- Naam: `vSwitch-Ext` (op beide hosts dezelfde naam, nodig voor de cluster)
- Adapter: **Embedded NIC 1**
- ✅ *Allow management operating system to share this network adapter*

```powershell
New-VMSwitch -Name "vSwitch-Ext" -NetAdapterName "Embedded NIC 1" -AllowManagementOS $true
```

Het IP van de host staat daarna op **vEthernet (vSwitch-Ext)**.

### Stap 2: ISO's

ISO's op de host in `C:\ISO\`. Gedownload op de server zelf via Edge (Microsoft Evaluation Center / microsoft.com/software-download/windows11).

### Stap 3: Server-VM via GUI

Hyper-V Manager → **Action → New → Virtual Machine**

| Stap | Keuze |
|------|-------|
| Name | `SRV-DC01` |
| Generation | 2 |
| Memory | 4096 MB |
| Networking | `vSwitch-Ext` |
| Disk | nieuwe VHDX, 60 GB |
| Installation | bootable image file → Server 2022 ISO |

Connect → **Start** → meteen een toets drukken bij *Press any key to boot from CD* → **Datacenter (Desktop Experience)** → Custom. Daarna IP, naam en tijdzone instellen.

### Stap 4: Client-VM via PowerShell

Eén commando per regel (backticks via iDRAC gaven typfouten):

```powershell
$vm  = "CL-01"
$iso = "C:\ISO\Windows11.iso"
New-VM -Name $vm -Generation 2 -MemoryStartupBytes 8GB -NewVHDPath "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\$vm.vhdx" -NewVHDSizeBytes 64GB -SwitchName "vSwitch-Ext"
Set-VMProcessor -VMName $vm -Count 2
Add-VMDvdDrive -VMName $vm -Path $iso
Set-VMFirmware -VMName $vm -FirstBootDevice (Get-VMDvdDrive -VMName $vm)
Set-VMKeyProtector -VMName $vm -NewLocalKeyProtector   # TPM voor Windows 11
Enable-VMTPM -VMName $vm
vmconnect localhost $vm   # VM pas starten in de viewer
```

In de viewer **Start** → toets drukken bij *Press any key to boot from CD* → **Windows 11 Pro** (Home kan niet in een domein) → lokaal account `Student`.

Andere ISO koppelen:

```powershell
Set-VMDvdDrive -VMName CL-01 -Path "C:\ISO\<nieuwe-naam>.iso"
```

Na de installatie (PowerShell als Administrator):

```powershell
Rename-Computer -NewName "CL-01"
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.21 -PrefixLength 24 -DefaultGateway 192.168.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8,8.8.4.4
Set-TimeZone -Id "Romance Standard Time"
Restart-Computer
```

### Testen (in beide VM's)

```powershell
ping 192.168.1.1
ping 8.8.8.8
nslookup google.com
```

### Problemen

**Probleem 1: fileserver `\\dt-srv-file1.ehb.local` niet bereikbaar**
- **Oorzaak:** de servers gebruiken `8.8.8.8` als DNS, en die kent het interne domein `ehb.local` niet. Van thuis (via VPN op iDRAC) is er bovendien geen andere toegang.
- **Oplossing:** ISO's rechtstreeks op de server gedownload.

**Probleem 2: Windows 11-VM: `0xc000014c` – Boot Configuration Data missing**
- **Oorzaak:** kapotte/onvolledige ISO (Insider-build 26300).
- **Oplossing:** Windows 11-ISO opnieuw gedownload en gekoppeld met `Set-VMDvdDrive`.

**Probleem 3: Windows 11-setup blijft hangen op *Let's connect you to a network***
- **Oorzaak:** geen DHCP, dus geen internet in de setup.
- **Oplossing:** **Shift+F10** →

```
start ms-cxh:localonly
```

of

```
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
shutdown /r /t 0
```

→ *I don't have internet* → lokaal account.

---

## Hyper-V D – Domain controller en domein

### Doel

De server-VM promoveren tot domain controller **DC-01** voor het domein **groep1.local**, en CL-01, HV-01 en HV-02 lid maken van het domein.

### Stap 1: DC voorbereiden

1. In de VM: Server Manager → Local Server → computernaam → **Change…** → `DC-01` → herstart.
2. Op de host: Hyper-V Manager → rechtsklik VM → **Rename** → `DC-01`.
3. Rechtsklik **DC-01** → **Settings** → **Automatic Start Action** → *Always start this virtual machine automatically*.

### Stap 2: AD DS-rol

Server Manager → Manage → Add Roles and Features → **Active Directory Domain Services** → Add Features → Install.

### Stap 3: Promoveren

Vlaggetje (of links **AD DS** → gele balk → **More…**) → **Promote this server to a domain controller**

| Stap | Keuze |
|------|-------|
| Deployment | *Add a new forest* → `groep1.local` |
| DC Options | DNS + Global Catalog, DSRM-wachtwoord |
| DNS Options | delegatie-waarschuwing negeren |
| NetBIOS | `GROEP1` |
| Paths | standaard |
| Prerequisites | **Install** (gele waarschuwingen zijn ok) |

Server herstart → inloggen als `GROEP1\Administrator`.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "groep1.local" -DomainNetbiosName "GROEP1" -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM") -Force
```

### Stap 4: DNS op de DC

1. Ethernet → IPv4 → Preferred DNS: `127.0.0.1`.
2. Tools → **DNS** → rechtsklik **DC-01** → Properties → **Forwarders** → `8.8.8.8`, `8.8.4.4`.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
Add-DnsServerForwarder -IPAddress 8.8.8.8,8.8.4.4
```

### Stap 5: Machines joinen

| Machine | Adapter voor DNS |
|---------|------------------|
| CL-01 | Ethernet |
| HV-01 / HV-02 | **vEthernet (vSwitch-Ext)** |

1. Preferred DNS: `192.168.1.20`, alternate leeg.
2. HV: Server Manager → Local Server → **WORKGROUP** / CL-01: `sysdm.cpl` → **Change…** → Domain: `groep1.local`.
3. `GROEP1\Administrator` → *Welcome to the groep1.local domain* → herstart.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "vEthernet (vSwitch-Ext)" -ServerAddresses 192.168.1.20
Add-Computer -DomainName "groep1.local" -Credential GROEP1\Administrator -Restart
```

### Testen

- DC-01: Tools → **Active Directory Users and Computers** → `groep1.local` → **Computers**: CL-01, HV-01, HV-02. DC-01 staat onder **Domain Controllers**.
- Op elke machine: `nslookup groep1.local` en `ping 8.8.8.8`.

> DC-01 draait als VM op een host die zelf lid is van het domein. Bij een herstart van die host is het domein weg tot de VM terug opgestart is.

### Problemen

**Probleem 1: melding "IP address is already assigned to another adapter" bij DNS instellen op HV-01**
- **Oorzaak:** DNS ingesteld op **Embedded NIC 1**. Sinds de vSwitch is dat enkel nog de fysieke uplink; het IP staat op **vEthernet (vSwitch-Ext)**.
- **Oplossing:** **No** → Cancel, DNS ingesteld op vEthernet (vSwitch-Ext).

### Nog te doen

- Windows Updates op HV-01 afwerken (staan op pauze → **Resume updates**)
- HV-02 joinen (medestudent)
