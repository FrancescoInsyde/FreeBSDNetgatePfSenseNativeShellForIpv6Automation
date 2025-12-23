# FreeBSDNetgatePfSenseNativeShellForIpv6Automation
Ce script porté sur une PfSense vous demande le préfice ipv6 / 56 de votre fullstack, et choisis au hasard des adresses pour chaque réseau (.pfsense_native_ipv6_full_staac). Il sauvegarde la configuration dans un fichier caché en répertoire root. Le programme .pfsense_ipv6_local_addresses attribue une adresse à une machine en fontion de son LAN.
#!/bin/sh
# native FreeBSD / pfSense script - OutSider.Ovh
# Copyright (C) 2025  Franck Bailliet (francesco@outsider.ovh)
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.

root@albertine ~# ./.ipv6
=== Config IPv6 OVH/pfSense NO DHCP ===
Tape ton préfixe OVH: 1975:baba:dada:caca::/56        
DEBUG: INPUT='1975:baba:dada:caca::/56'
✅ Préfixe: 1975:baba:dada:caca::::/56
DNS IPv4 par défaut ? (o/n): \c
n
DNS1: \c

DNS2: \c

DNS3: \c

✅ DNS Custom:   

14) System → General → DNS Servers:
   
   
   
✅ /root/.ipv6_pfSense.conf généré !

=== pfSense 6 LANs WiFi OVH (NO DHCP - SLAAC ONLY) ===
WAN   : 1975:baba:dada:caca:::3625::1/64
LAN   : 1975:baba:dada:caca:::0b89::1/64 (PME)
OPT1  : 1975:baba:dada:caca:::7d68::1/64 (Assos)
OPT2  : 1975:baba:dada:caca:::59e2::1/64 (Guest)
OPT3  : 1975:baba:dada:caca:::781b::1/64 (IoT)
WIFI  : 1975:baba:dada:caca:::5322::1/64 (WiFi)
OPT4  : 1975:baba:dada:caca:::5f06::1/64 (Home)

🔥 COPIE-COLLÉ CONSOLE pfSense (NO DHCP):
1) Assign Interfaces → WAN IPv6 Static → 1975:baba:dada:caca:::3625::1 /64
   LAN → 1975:baba:dada:caca:::0b89::1 /64
   OPT1 → 1975:baba:dada:caca:::7d68::1 /64
   OPT2 → 1975:baba:dada:caca:::59e2::1 /64
   OPT3 → 1975:baba:dada:caca:::781b::1 /64
   OPT4 → 1975:baba:dada:caca:::5322::1 /64

14) Services → DHCPv6 → TOUS → DISABLE (SLAAC ONLY)
8) Firewall → Rules → Pass LAN net → Any (tous LANs)
TEST: ping6 ipv6.google.com
