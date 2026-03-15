# ⚙️ ansible-network

Playbooks Ansible para automação de redes — backup de configurações Cisco IOS, gerenciamento de VLANs e integração com cloud (GCP/AWS). Desenvolvido com base em experiência prática em ambientes NOC corporativos.

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=flat&logo=cisco&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)

---

## 📁 Estrutura

```
ansible-network/
├── ansible.cfg
├── requirements.yml
├── inventory/
│   └── hosts.yml              # Inventário de dispositivos
└── playbooks/
    ├── backup_cisco.yml       # Backup running-config + upload GCS
    └── configure_vlans.yml    # Criação e configuração de VLANs
```

---

## 🚀 Como usar

### Pré-requisitos

```bash
pip install ansible
ansible-galaxy collection install -r requirements.yml
```

### Configurar credenciais (Ansible Vault)

```bash
# Criar arquivo de credenciais criptografado
ansible-vault create group_vars/all/vault.yml
```

Conteúdo do vault:
```yaml
vault_net_user: seu_usuario
vault_net_password: sua_senha
vault_enable_password: enable_secret
```

### 1. Backup de configuração Cisco

Faz backup do running-config de todos os switches/roteadores e salva localmente com timestamp. Opcionalmente sobe para o GCP Cloud Storage.

```bash
# Backup simples
ansible-playbook playbooks/backup_cisco.yml --ask-vault-pass

# Com upload para GCS
ansible-playbook playbooks/backup_cisco.yml \
  -e "gcs_bucket=meu-bucket-backups gcp_project=meu-projeto" \
  --ask-vault-pass
```

**Saída gerada:**
```
backups/
└── sw-core-01/
    ├── running_20250314_143022.cfg
    └── metadata_20250314_143022.yml
```

### 2. Configurar VLANs

Cria as VLANs definidas, configura portas trunk e access, e salva a configuração.

```bash
ansible-playbook playbooks/configure_vlans.yml --ask-vault-pass
```

Para rodar apenas em um switch específico:
```bash
ansible-playbook playbooks/configure_vlans.yml \
  --limit sw-core-01 \
  --ask-vault-pass
```

Para simular sem aplicar (`--check`):
```bash
ansible-playbook playbooks/configure_vlans.yml --check --ask-vault-pass
```

---

## ☁️ Integração GCP

### Rodar o Ansible a partir de uma VM GCP

```bash
# Criar VM para automação de rede
gcloud compute instances create ansible-controller \
  --machine-type e2-micro \
  --image-family ubuntu-2204-lts \
  --image-project ubuntu-os-cloud \
  --tags ansible-controller

# Instalar Ansible
gcloud compute ssh ansible-controller --command \
  "sudo apt update && sudo apt install -y python3-pip && pip3 install ansible"

# Copiar projeto
gcloud compute scp --recurse ansible-network/ ansible-controller:~/ansible-network
```

### Service Account para GCS (backup em nuvem)

```bash
# Criar SA com permissão de Storage Object Creator
gcloud iam service-accounts create ansible-backup \
  --display-name "Ansible Network Backup"

gcloud projects add-iam-policy-binding SEU_PROJETO \
  --member "serviceAccount:ansible-backup@SEU_PROJETO.iam.gserviceaccount.com" \
  --role "roles/storage.objectCreator"

# Baixar chave
gcloud iam service-accounts keys create ./gcp-sa.json \
  --iam-account ansible-backup@SEU_PROJETO.iam.gserviceaccount.com
```

---

## 🔒 Boas práticas de segurança

- Nunca commite senhas — use sempre `ansible-vault`
- O arquivo `group_vars/all/vault.yml` está no `.gitignore`
- Credenciais GCP: use variáveis de ambiente (`GOOGLE_APPLICATION_CREDENTIALS`) em CI/CD
- Recomendado: usar SSH keys ao invés de senha para dispositivos que suportam

---

## 🔗 Conecte-se

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaua7k-blue?logo=linkedin)](https://linkedin.com/in/kaua7k)
[![GitHub](https://img.shields.io/badge/GitHub-kaua7k-black?logo=github)](https://github.com/kaua7k)
