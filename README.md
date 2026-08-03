# ANS ANSIBLE

Adalah repository untuk menyimpan playbook ansible yang digunakan untuk kebutuhan internal dalam mengelola infrastruktur dan aplikasi.

### Struktur Direktori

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

1. Pastikan host target sudah terdaftar di file inventaris.
2. Export konfigurasi OpenVPN client & Simpan ke `playbooks/files/openvpn/client.conf`.
3. Jalankan playbook dengan perintah berikut:

```bash
ansible-playbook -i inventory openvpn-client.yml
```
