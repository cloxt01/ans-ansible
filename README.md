# ANS ANSIBLE

Adalah repository untuk menyimpan playbook ansible yang digunakan untuk kebutuhan internal dalam mengelola infrastruktur dan aplikasi.

## Struktur Direktori

```
.
├── host_vars
├── key
├── inventory
└── playbooks
   └── files
```

- `host_vars` berisi file konfigurasi variabel untuk setiap host.

- `key` berisi file kunci SSH/private key untuk autentikasi.

- `inventory` berisi file inventaris host.

- `playbooks` berisi file playbook ansible.
- `playbooks/files` berisi file-file yang digunakan dalam playbook.

## Dokumentasi

### 1. openvpn-client

adalah playbook untuk menginstal dan mengkonfigurasi OpenVPN client pada host target.

Playbook : `playbooks/openvpn-client.yml`

**Penggunaan:**

1. Pastikan host target sudah terdaftar di file `inventory`.
2. Sesuaikan hosts target pada file playbook.
3. Export konfigurasi OpenVPN client & Simpan ke `playbooks/files/openvpn/client.conf`.
4. Jalankan playbook dengan perintah berikut:

```bash
ansible-playbook -i inventory playbooks/openvpn-client.yml
```

### 2. node_exporter

adalah playbook untuk menginstal dan mengkonfigurasi node_exporter service pada host target. Digunakan untuk mengumpulkan data metrik server.

Playbook : `playbooks/node_exporter.yml`

**Penggunaan:**

1. Pastikan host target sudah terdaftar di file `inventory`.
2. Sesuaikan hosts target pada file playbook.
3. Jalankan playbook dengan perintah berikut:

```bash
ansible-playbook -i inventory playbooks/node_exporter.yml
```

### 3. snmp_exporter

adalah playbook untuk menginstal dan mengkonfigurasi snmp_exporter service pada host target. Ini juga berfungsi untuk mengumpulkan data metrik dari perangkat snmp seperti mikrotik dan sebagainya.

Playbook : `playbooks/snmp_exporter.yml`

**Penggunaan:**

1. Pastikan host target sudah terdaftar di file `inventory`.
2. Sesuaikan hosts target pada file playbook.
3. Jalankan playbook dengan perintah berikut:

```bash
ansible-playbook -i inventory playbooks/snmp_exporter.yml
```
### 4. grafana

adalah playbook untuk menginstal dan mengkonfigurasi grafana service pada host target.
Playbook : `playbooks/grafana.yml`

**Penggunaan:**

1. Pastikan host target sudah terdaftar di file `inventory`.
2. Sesuaikan hosts target pada file playbook.
3. Jalankan playbook dengan perintah berikut:

```bash
ansible-playbook -i inventory playbooks/grafana.yml
```
