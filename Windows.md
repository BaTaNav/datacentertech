# Documentatie – Datacenter Technologies (Windows Server / Hyper-V)

VMware-labo: zie [README.md](README.md).

## Inhoud

- [Server- en loginoverzicht](#server--en-loginoverzicht)
- [Hyper-V A – Windows Server 2022 + Hyper-V installatie](#hyper-v-a--windows-server-2022--hyper-v-installatie)
- [Hyper-V B – Management netwerk](#hyper-v-b--management-netwerk)
- [Hyper-V C – Virtuele machines](#hyper-v-c--virtuele-machines)
- [Hyper-V D – Domain controller en domein](#hyper-v-d--domain-controller-en-domein)
- [Hyper-V E – VLANs en tweede vSwitch](#hyper-v-e--vlans-en-tweede-vswitch)
- [Hyper-V F – Storage (iSCSI)](#hyper-v-f--storage-iscsi)
- [Hyper-V G – Failover cluster](#hyper-v-g--failover-cluster)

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



---

## Hyper-V E – VLANs en tweede vSwitch

### Doel

VLANs voor Production, DMZ, Live Migration en Storage op de Cisco-switch, twee trunks naar de HV-servers, één access-poort voor de SAN en per host een tweede vSwitch (via PowerShell) met host-adapters voor Live Migration en Storage.

### VLAN- en IP-plan

| VLAN | Naam | Subnet | HV-01 | HV-02 |
|------|------|--------|-------|-------|
| 10 | Production | – | – | – |
| 20 | DMZ | – | – | – |
| 30 | LiveMigration | 192.168.30.0/24 | `192.168.30.10` | `192.168.30.11` |
| 40 | Storage | 192.168.40.0/24 | `192.168.40.2` | `192.168.40.3` |

SAN (Synology NAS-2): `192.168.40.100` (Storage), beheer via `https://10.2.171.226:5001`.

### Bekabeling

| Poort | Functie |
|-------|---------|
| Gi1/0/7 | Trunk naar HV-server (vSwitch-Trunk) |
| Gi1/0/8 | Trunk naar HV-server (vSwitch-Trunk) |
| Gi1/0/5 | Access VLAN 40 – SAN |
| Gi1/0/10 | Oude teaming-trunk (ESXi), niet gebruikt |

### Configuratie switch

VLANs, trunks en access-poort bestonden al van het VMware-labo. Enkel VLAN 30 hernoemd:

```
enable
configure terminal
vlan 30
 name LiveMigration
end
write memory
```

Controle:

```
show vlan brief
show interfaces trunk
show mac address-table dynamic vlan 30
```

### Configuratie Hyper-V (per host, PowerShell)

Trunk-NIC: **Embedded NIC 2** (Embedded NIC 1 = management / vSwitch-Ext).

```powershell
New-VMSwitch -Name "vSwitch-Trunk" -NetAdapterName "Embedded NIC 2" -AllowManagementOS $false
Add-VMNetworkAdapter -ManagementOS -SwitchName "vSwitch-Trunk" -Name "LiveMigration"
Set-VMNetworkAdapterVlan -ManagementOS -VMNetworkAdapterName "LiveMigration" -Access -VlanId 30
New-NetIPAddress -InterfaceAlias "vEthernet (LiveMigration)" -IPAddress 192.168.30.10 -PrefixLength 24
Add-VMNetworkAdapter -ManagementOS -SwitchName "vSwitch-Trunk" -Name "Storage"
Set-VMNetworkAdapterVlan -ManagementOS -VMNetworkAdapterName "Storage" -Access -VlanId 40
New-NetIPAddress -InterfaceAlias "vEthernet (Storage)" -IPAddress 192.168.40.2 -PrefixLength 24
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

Op HV-02 dezelfde commando's met `.30.11` en `.40.3`. Geen gateway op deze adapters. Production en DMZ krijgen geen host-adapter (enkel voor VMs).

### Testen

```powershell
Get-VMNetworkAdapterVlan -ManagementOS   # LiveMigration Access 30, Storage Access 40
ping 192.168.30.11
ping 192.168.40.3
ping 192.168.40.100
```

Op de switch: `show mac address-table dynamic vlan 30` → twee Hyper-V MAC-adressen (`0015.5dxx.xxxx`) op Gi1/0/7 en Gi1/0/8.

### Problemen

**Probleem 1: MAC-adressentabel van de trunkpoorten leeg**
- **Oorzaak:** Windows stuurde enkel ongetagd verkeer (VLAN 1), dat niet toegelaten is op de trunks (VLAN 10–40).
- **Oplossing:** eerst de vSwitch + getagde LiveMigration-adapter aangemaakt en gepingd. Daarna verscheen het MAC-adres in VLAN 30.

**Probleem 2: `New-NetIPAddress : Invalid parameter InterfaceAlias vEthernet (Storage)`**
- **Oorzaak:** de Storage-adapter was nog niet aangemaakt.
- **Oplossing:** `Add-VMNetworkAdapter` + `Set-VMNetworkAdapterVlan` voor Storage, daarna het IP.

**Probleem 3: verkeerd Storage-IP**
- **Oorzaak:** eerst het beheer-IP van de NAS (`10.2.171.226`) en daarna het IP van de SAN zelf (`192.168.40.100`) ingegeven → IP-conflict.
- **Oplossing:** fout IP verwijderd en het IP-plan van het VMware-labo gevolgd (`.40.2` / `.40.3`):

```powershell
Remove-NetIPAddress -InterfaceAlias "vEthernet (Storage)" -IPAddress 192.168.40.100 -Confirm:$false
```

---

## Hyper-V F – Storage (iSCSI)

### Doel

De toegekende LUN op de SAN zichtbaar maken als disk via de iSCSI-initiator.

### Gegevens SAN

| Target | IQN | Host |
|--------|-----|------|
| Target-4-1 | `iqn.2000-01.com.synology:NAS-2.Target-1.20d41b56c65` | HV-01 (192.168.40.2) |
| Target-4-2 | `iqn.2000-01.com.synology:NAS-2.Target-12.20d41b56c65` | HV-02 (192.168.40.3) |

Beide targets geven toegang tot **LUN-4** (250 GB).

### Stappen

1. **Server Manager → Tools → iSCSI Initiator** → service starten (**Yes**).
2. Tabblad **Targets** → Target: `192.168.40.100` → **Quick Connect…**
3. Het eigen target (HV-01: Target-1, HV-02: Target-12) op **Connected** → Done. Andere targets van andere groepen niet verbinden.
4. **Disk Management** (enkel op **HV-01**): disk **Online** → **Initialize Disk** (GPT) → **New Simple Volume** (NTFS, label `SAN-CSV`).
5. Op **HV-02** blijft de disk **Offline**.

Controle:

```powershell
Get-IscsiConnection   # InitiatorAddress = Storage-IP van de host
Get-Disk
```

### Problemen

**Probleem 1: target verbonden, maar geen disk in Disk Management (Devices leeg)**
- **Oorzaak:** de Windows-initiators hadden geen rechten op LUN-4 (enkel nog de oude ESXi-hosts).
- **Oplossing:** in de Synology (SAN Manager) bij **LUN-4** de permissions op **Allow all** gezet. Daarna target **Disconnect → Connect** en **Rescan Disks**.

> Allow all laat elke initiator op het storage-netwerk toe. Netter: enkel HV-01 en HV-02 (Read/Write).

**Probleem 2: LUN-4 status Degraded**
- Melding op de Synology zelf (storage pool). Geen invloed op de werking van de LUN.

---

## Hyper-V G – Failover cluster

### Doel

Een failover cluster bouwen van HV-01 en HV-02 met de SAN-disk als Cluster Shared Volume.

### Gegevens

| Veld | Waarde |
|------|--------|
| Clusternaam | `HV-CLUSTER.groep1.local` |
| Cluster-IP | `192.168.1.30` |
| Nodes | HV-01, HV-02 |
| CSV | `C:\ClusterStorage\Volume1` (Cluster Disk 1, 250 GB) |
| Quorum | File Share Witness `\\DC-01\Witness` |

### Stap 1: Validatie

Tests voor validatie alleen op HV-01 runnen

Ingelogd als `GROEP1\Administrator` → **Failover Cluster Manager** → **Validate Configuration…** → HV-01, HV-02 → **Run all tests**.

### Stap 2: Cluster aanmaken

**Create Cluster…** → naam `HV-CLUSTER` → enkel netwerk `192.168.1.0/24` → `192.168.1.30` → *Add all eligible storage* aangevinkt → Finish.

### Stap 3: Quorum

witness folder moet je maken op dc-01 vm niet op de server zelf

Op de DC: map `C:\Witness` → **Advanced Sharing** → share `Witness` → **Permissions** en **Security**: `HV-CLUSTER` (Object Types: Computers) **Full Control**.

Failover Cluster Manager → rechtsklik cluster → **More Actions → Configure Cluster Quorum Settings…** → *Select the quorum witness* → **File share witness** → `\\DC-01\Witness` → Finish.

### Stap 4: CSV

**Storage → Disks** → rechtsklik **Cluster Disk 1** → **Remove from Cluster Group** (→ Available Storage) → **Add to Cluster Shared Volumes**.

Op beide hosts bestaat nu `C:\ClusterStorage\Volume1`.

### Stap 5: Netwerken

**Networks** → per netwerk rechtsklik → **Properties**:

| Subnet | Naam | Rol |
|--------|------|-----|
| 192.168.1.0/24 | Management | cluster + clients |
| 192.168.30.0/24 | LiveMigration | enkel cluster |
| 192.168.40.0/24 | Storage | geen clusterverkeer |
| 169.254.x.x | ongebruikt | geen clusterverkeer |

Rechtsklik **Networks** → **Live Migration Settings…** → enkel **LiveMigration** aanvinken.

### Stap 6: Hyper-V standaardpaden (beide hosts)

Hyper-V Manager → **Hyper-V Settings…**
- Virtual Hard Disks: `C:\ClusterStorage\Volume1\VHDs`
- Virtual Machines: `C:\ClusterStorage\Volume1\VMs`

> DC-01 en CL-01 blijven op de lokale storage van HV-01: de cluster heeft AD nodig om op te starten.

### Problemen

**Probleem 1: validatie – Hyper-V Network Resource Pool**
- **Oorzaak:** HV-02 had een extra vSwitch "Broadcom NetXtreme Gigabit Ethernet #6 - Virtual Switch" die HV-01 niet had.
- **Oplossing:** die vSwitch verwijderd op HV-02. Op beide hosts enkel `vSwitch-Ext` en `vSwitch-Trunk`.

**Probleem 2: validatie – Network Communication (UDP 3343)**
- **Oorzaak:** ongebruikte adapter **SLOT 1 Port 2** op HV-01 (enkel 169.254-adres) zat op hetzelfde clusternetwerk als de extra vSwitch op HV-02.
- **Oplossing:** adapter uitgeschakeld:

```powershell
Disable-NetAdapter -Name "SLOT 1 Port 2" -Confirm:$false
```

**Probleem 3: validatie – Failed to find or allocate arbitration sectors (MSR ontbreekt, 0x80070022)**
- **Oorzaak:** de disk was via Disk Management geïnitialiseerd zonder Microsoft Reserved Partition.
- **Oplossing:** disk opnieuw aangemaakt via PowerShell op HV-01:

```powershell
Set-Disk -Number 1 -IsOffline $false
Set-Disk -Number 1 -IsReadOnly $false
Clear-Disk -Number 1 -RemoveData -RemoveOEM -Confirm:$false
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -UseMaximumSize -AssignDriveLetter | Format-Volume -FileSystem NTFS -NewFileSystemLabel "SAN-CSV" -Confirm:$false
Get-Partition -DiskNumber 1   # Reserved + Basic
```

**Probleem 4: SAN-disk automatisch als disk witness gebruikt**
- **Oorzaak:** bij het aanmaken van de cluster kiest Windows de enige gedeelde disk als quorum-witness. Daardoor kon hij geen CSV worden.
- **Oplossing:** quorum op File Share Witness gezet, daarna de disk uit de Cluster Group gehaald en aan de CSV toegevoegd.

**Probleem 5: "An error occurred getting information for the file share 'Witness'"**
- **Oorzaak:** de share was niet bereikbaar vanaf HV-01.
- **Oplossing:** share-pad en DC-naam nagekeken (`Test-Path \\DC-01\Witness`), daarna lukte de wizard.

### Nog te doen

- Windows Updates op HV-01 (pending reboot)
- Multiple Sessions op Target-4-2 (Synology) nakijken
