# enterprise-multi-site-eigrp-gre-acl-lab
Implementasi jaringan multi-site (Site A &amp; Site B) menggunakan EIGRP AS 10, GRE Tunnel, Layer 3 EtherChannel, NAT Overload, Standard &amp; Extended ACL pada Cisco Packet Tracer.

# Enterprise Multi-Site Network: EIGRP, GRE Tunnel, L3 EtherChannel, NAT & ACL

Implementasi simulasi jaringan enterprise multi-site (**Site A** dan **Site B**) menggunakan **Cisco Packet Tracer**. Proyek ini mencakup segmentasi 11 VLAN, Switched Virtual Interface (SVI), Router-on-a-Stick, Layer 3 EtherChannel, dynamic routing EIGRP AS 10, GRE Tunnel site-to-site, NAT Overload, serta filtering lalu lintas menggunakan Standard dan Extended Access Control List (ACL).

![Topologi Jaringan Multi-Site](images/01-topology-overview.png)

---

## Arsitektur & Fitur Jaringan

* **Segmentasi VLAN & Trunking (802.1Q):**
  * **Site A:** 5 VLAN (`VLAN 10–30` dikelola oleh `MLS1`, `VLAN 40–50` dikelola oleh `R2`) across `SW1–SW5`.
  * **Site B:** 6 VLAN (`VLAN 60–80` dikelola oleh `MLS2`, `VLAN 90–110` dikelola oleh `MLS3`) across `SW6–SW11`.
* **Layer 3 EtherChannel (LACP):** Agregasi link `Fa0/2–3` (`Port-Channel 1`) antara `MLS2` dan `MLS3` menggunakan subnet `90.80.213.0/24`.
* **DHCP Server Terpusat:** Distribusi IP otomatis per VLAN pada `MLS1`, `R2`, `MLS2`, dan `MLS3` dengan DNS Server `8.8.8.8`.
* **Dynamic Routing EIGRP (AS 10) & Redistribusi Default Route:** Seluruh perangkat layer-3 bertukar rute secara dinamis dan menerima *default route* (`D*EX 0.0.0.0/0`) dari border router `R1` dan `R3`.
* **GRE Tunnel Site-to-Site:** Koneksi privat antar-cabang melalui `Tunnel0` (`10.20.30.1/30` ↔ `10.20.30.2/30`) di atas jaringan publik.
* **NAT Overload (PAT):** Translasi alamat lokal menuju internet (`google.com`) pada `R1` dan `R3` menggunakan `access-list 1`.
* **Access Control List (ACL):**
  * `blokirVlan10` (*Standard ACL* pada `MLS1` direction `out`): Memblokir akses internet khusus untuk subnet VLAN 10 (`192.168.10.0/24`).
  * `VlanKetuaSpesial` (*Extended ACL* pada `MLS3` direction `out`): Mengizinkan hanya layanan **DNS (UDP 53)** dan **HTTPS (TCP 443)** menuju server `8.8.8.8`, serta memblokir HTTP dan ICMP ping.

---

## Ringkasan Pengalamatan IP

| Segmen / Perangkat | Interface | IP Address / Subnet | Keterangan |
| :--- | :--- | :--- | :--- |
| **WAN Site A (R1)** | `Fa1/0` | `10.70.10.6/30` | Gateway ISP: `10.70.10.5` |
| **WAN Site B (R3)** | `Fa0/0` | `10.70.10.10/30` | Gateway ISP: `10.70.10.9` |
| **GRE Tunnel** | `Tunnel0` | `10.20.30.0/30` | R1: `.1`, R3: `.2` |
| **Site A Core** | `R1` ↔ `MLS1` / `R2` | `90.80.111.0/24`, `90.80.12.0/24` | Uplink Distribusi Site A |
| **Site B Core** | `R3` ↔ `MLS2` / `MLS3` | `90.80.122.0/24`, `90.80.123.0/24` | Uplink Distribusi Site B |
| **L3 EtherChannel** | `Po1` (`MLS2` ↔ `MLS3`) | `90.80.213.0/24` | LACP Active (`Fa0/2–3`) |
| **VLAN Site A** | `VLAN 10, 20, 30, 40, 50` | `192.168.10.0/24` – `192.168.50.0/24` | Siswa, Guru, TU, Admin, Keuangan |
| **VLAN Site B** | `VLAN 60, 70, 80, 90, 100, 110` | `192.168.60.0/24` – `192.168.110.0/24` | Kesiswaan, Pendidikan, Ketertiban, Bendahara, Sekertaris, Ketua |

---


## Isi Repository

* `topology/` — File simulasi Cisco Packet Tracer (`.pkt`).
* `configs/` — Ekspor konfigurasi `running-config` seluruh Router, Multilayer Switch, dan Access Switch.
* `docs/` — Laporan teknis lengkap dalam format dokumen Word (`.docx`).
* `images/` — Tangkapan layar topologi dan bukti verifikasi CLI.

---

**Author:** Reza Putra Sitanggang, S.Kom
