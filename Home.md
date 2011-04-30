Introduction
============

[LLDP][1] (Link Layer Discovery Protocol) (also known as 802.1ab) is
an industry standard protocol designed to supplant proprietary
Link-Layer protocols such as Extreme's EDP (Extreme Discovery
Protocol) and [CDP][2] (Cisco Discovery Protocol). The goal of LLDP is
to provide an inter-vendor compatible mechanism to deliver Link-Layer
notifications to adjacent network devices.

lldpd is a lldp daemon for GNU/Linux and implements both reception and
sending. It supports both LLDP and [LLDP-MED][3] (contributed by
Michael Hanig). It also implements an SNMP subagent for net-snmp to
get local and remote LLDP information. The LLDP MIB is partially
implemented but the most useful tables are here.

lldpd supports bridge, vlan and bonding. bonding need to be done on
real physical devices, not on bridges, vlans, etc. However, vlans can
be mapped on the bonding device. You can bridge vlan but not add vlans
on bridges. More complex setups may give false results.

A small utility, `lldpctl`, allows to query information collected
through the command line.

lldpd also implements CDP (Cisco Discovery Protocol), FDP (Foundry
Discovery Protocol), SONMP (Nortel Discovery Protocol) and EDP
(Extreme Discovery Protocol). However, recent versions of IOS should
support LLDP and most Extreme stuff support LLDP. When a EDP, CDP or
SONMP frame is received on a given interface, lldpd starts sending
EDP, CDP or SONMP frame on this interface. Informations collected
through EDP/CDP/FDP/SONMP are integrated with other informations and
can be queried with lldpctl or through SNMP.

With the help of lldpd, you can get a map of your network. You may
also want to look at [Wiremaps][4] or [NetDisco][5] which
are a web application that helps you to see what is connected to where. 

[1]: http://en.wikipedia.org/wiki/LLDP
[2]: http://en.wikipedia.org/wiki/Cisco_Discovery_Protocol
[3]: http://en.wikipedia.org/wiki/LLDP-MED
[4]: https://github.com/vincentbernat/wiremaps/wiki
[5]: http://www.netdisco.org

Installation
============

From source
-----------

Here are the current releases:

 - [lldpd 0.5.2][6]: this is the current stable release
 - [lldpd 0.4.2][7]: this is the old stable release

[6]: https://github.com/vincentbernat/lldpd/zipball/0.5.2
[7]: https://github.com/vincentbernat/lldpd/zipball/0.4.2

You can also grab the bleeding-edge code from the git repository:

    git clone git://git.luffy.cx/lldpd.git

lldpd uses autotools. So, you should get ready with:

    ./configure
    make
    sudo make install

You need development files for [Net-SNMP][8] if you want to compile AgentX subagent.

[8]: http://www.net-snmp.org

Packages
--------

lldpd is available in Debian [unstable][9] and Ubuntu [Lucid][10]. You can get ready with:

    apt-get install lldpd

[9]: http://packages.debian.org/unstable/lldpd 
[10]: http://packages.ubuntu.com/lucid/lldpd

If lldpd is not present in your distribution or is too old, you can
use one of the repository available at this URL:

 http://widehat.opensuse.org/repositories/home:/vbernat/

For example, if you need lldpd on Debian Lenny (5.0), add the
following line in your `/etc/apt/sources.list`:

    deb http://widehat.opensuse.org/repositories/home:/vbernat/Debian_5.0/ ./

Then use the following command to add the apt key to your system:

     curl http://widehat.opensuse.org/repositories/home:/vbernat/Debian_5.0/Release.key | sudo apt-key add -

For Redhat Enterprise Linux, Fedora, CentOS, OpenSUSE and SLES, there
are also repositories available at the above URL. This repository uses
the [openSUSE Build Service][11]. Kudos to
Novell for this service.

[11]: https://build.opensuse.org/

Usage
====

A manual page is shipped with the distribution. You should also be able to get help with:

     lldpd -h

By default, only LLDP is enabled. Use additional switches to enable CDP, EDP and SONMP :

```
lldpd -s -c # enable CDP and SONMP
lldpd -c -e # enable CDP and EDP
lldpd -x -s -c -e # enable CDP, EDP, SONMP and AgentX SNMP agent
```

If you want to see what is happening, you can use ```-d``` switch:

```
lldpd -d  # stay in foreground
lldpd -dd # stay in foreground and be verbose
```

Once running, lldpd turns itself as a daemon and send all its logs
through syslog. You can use ```lldpctl``` without any argument to get
the discovered neighbors. Here is an output example after discovering
a Cisco switch using CDP:

```
Interface: tun-cisco
 ChassisID: ciscotest (local)
 SysName:   ciscotest
 SysDescr:  
   cisco 7206VXR running on
   Cisco Internetwork Operating System Software 
   IOS (tm) 7200 Software (C7200-P-M), Version 12.2(46), RELEASE SOFTWARE (fc1)
   Copyright (c) 1986-2007 by cisco Systems, Inc.
   Compiled Thu 26-Apr-07 21:56 by pwade
 MgmtIP:    172.19.18.2
 Caps:      Station(E) 

 PortID:    ca:00:50:7b:00:00 (MAC)
 PortDescr: FastEthernet0/0

   Autoneg: not supported/not enabled
   MAU oper type: unknown (0)
```

If you have hardware supporting LLDP, you should also be able to see
the system on the remote system. For example, on a Nortel switch:

```
-------------------------------------------------------------------------------
                            lldp neighbor                                      
-------------------------------------------------------------------------------
Port: 3     Index: 1                  Time: 0 days, 00:00:50                   
        ChassisId: MAC address        00:11:d8:56:2c:5a                        
        PortId:    Interface name     lan                                     
        SysName:   zoro                                                       
        SysDescr:  Linux 2.6.24.2-zoro.18 #1 Thu Feb 14 21:39:37 CET 2008 i686 
                   

 PVID:                                PPVID Supported: none                    
 VLAN Name List: 17,20,89             PPVID Enabled: none                      
 VLAN:  17 Name: lan.17               VLAN:  20 Name: lan.20               
 VLAN:  89 Name: lan.89               

 Dot3-MAC/PHY Auto-neg: supported/enabled       OperMAUtype:  100BaseTXFD
 PMD auto-neg:          10Base(T, TFD), 100Base(TX, TXFD)
-------------------------------------------------------------------------------
Sys capability: O-Other; R-Repeater; B-Bridge; W-WLAN accesspoint; r-Router;
T-Telephone; D-DOCSIS cable device; S-Station only.
```

If CDP, EDP or SONMP are enabled, you should also see your system on
remote systems supporting those protocols. For example, on a Cisco
switch supporting only CDP:

```
ciscotest#show cdp neighbors 
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater

Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
zoro             Fas 0/0            104                   Linux     tun-cisco
```

You should also look at [README][12] to get some additional
information. With a recent kernel (2.6.27 or better), lldpd is able to
handle bonds in a more sensible manner.

[12]: https://github.com/vincentbernat/lldpd/blob/master/README.md

More information
================

 * [[SNMP AgentX support]]
 * [[Compatible switches and routers]]
 * [[Status of bonding support]]

Other softwares
===============

 * [OpenLLDP][13] is another implementation of LLDP. It supports
   several OS (Windows, Mac OS X, *BSD) and LLDP-MED extensions but
   does not include an SNMP subagent or the support for CDP/SONMP/EDP.
 * [ladvd][14] is an implementation of LLDP and CDP. It only
   supports sending and reception, is multiplatform and seems to
   handle correctly bonds, vlans and bridge. It also handles IPv6
   (while lldpd does not).
 * [lldpad][15] is an implementation from Intel. It features some
   advanced features like support of DCBX and EVB.

[13]: http://openlldp.sourceforge.net
[14]: http://blinkenlights.nl/software/ladvd/
[15]: http://www.open-lldp.org/open-lldp
