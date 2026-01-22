# Lab Vagrant + Ansible

Este laboratório tem como objetivo demonstrar, de forma prática e didática, a criação de um ambiente local com **Vagrant** e **VirtualBox**, seguido do provisionamento de serviços com **Ansible**. Ao final, duas máquinas virtuais estarão em execução, ambas configuradas automaticamente com **Nginx**.

---

## 1. Pré-requisitos do ambiente host

Antes de iniciar, é importante garantir que o host suporta virtualização e possui as ferramentas necessárias instaladas.

### Verificar suporte a virtualização

```bash
lsmod | grep kvm
```

Este comando verifica se os módulos do **KVM** estão carregados. Mesmo utilizando o VirtualBox, a presença desses módulos indica que a virtualização por hardware está habilitada no sistema.

---

### Atualizar a lista de pacotes

```bash
sudo apt update
```

Atualiza o índice de pacotes do sistema para garantir que as instalações utilizem versões recentes e compatíveis.

---

### Instalar o VirtualBox

```bash
sudo apt install virtualbox
```

O **VirtualBox** será o provider de virtualização utilizado pelo Vagrant para criar e gerenciar as máquinas virtuais.

---

## 2. Instalação do Vagrant

O Vagrant é responsável por definir e automatizar a criação das VMs.

### Adicionar a chave GPG da HashiCorp

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

Importa a chave de assinatura dos pacotes da HashiCorp, garantindo a integridade e autenticidade do Vagrant.

---

### Adicionar o repositório oficial

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Adiciona o repositório oficial da HashiCorp ao sistema para permitir a instalação e atualização do Vagrant.

---

### Atualizar novamente os pacotes

```bash
sudo apt update
```

Necessário para que o sistema reconheça o novo repositório.

---

### Instalar o Vagrant

```bash
sudo apt install vagrant
```

Instala o Vagrant no host.

---

### Verificar a instalação

```bash
vagrant --version
```

Exemplo de saída:

```
Vagrant 2.4.9
```

---

## 3. Criação do ambiente Vagrant

### Criar o arquivo de configuração

```bash
vim Vagrantfile
```

O arquivo `Vagrantfile` descreve toda a infraestrutura das máquinas virtuais.

---

### Conteúdo do `Vagrantfile`

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  config.vm.define "server1" do |s|
    s.vm.hostname = "server1"
    s.vm.network "private_network", ip: "192.168.56.10"
  end

  config.vm.define "server2" do |s|
    s.vm.hostname = "server2"
    s.vm.network "private_network", ip: "192.168.56.11"
  end
end
```

**Explicação:**

* Utiliza a box `ubuntu/jammy64`
* Cria duas VMs (`server1` e `server2`)
* Define hostnames e IPs fixos em rede privada

---

### Subir as máquinas virtuais

```bash
vagrant up
```

Cria e inicializa as duas VMs conforme definido no `Vagrantfile`.

---

### Acessar as máquinas via SSH

```bash
vagrant ssh server1
vagrant ssh server2
```

Permite acesso direto às VMs para validações ou inspeções manuais.

---

## 4. Instalação e configuração do Ansible

### Instalar o Ansible no host

```bash
sudo apt install -y ansible
```

O Ansible será utilizado para automatizar a configuração das máquinas.

---

### Verificar a versão

```bash
ansible --version
```

Exemplo:

```
ansible [core 2.16.3]
```

---

### Criar a estrutura do projeto Ansible

```bash
mkdir -p ansible/{inventories,playbooks,roles}
```

Cria a estrutura base para organização do inventory, playbooks e roles.

---

### Criar o arquivo de configuração do Ansible

```bash
touch ansible/ansible.cfg
```

Centraliza configurações como inventory padrão e parâmetros de conexão SSH.

---

### Estrutura final do projeto

```text
.
├── Vagrantfile
└── ansible
    ├── ansible.cfg
    ├── inventories
    │   └── hosts.ini
    └── playbooks
        └── nginx.yml
```

---

## 5. Execução do playbook

### Acessar o diretório do Ansible

```bash
cd ansible
```

Garante que o `ansible.cfg` e o inventory sejam carregados corretamente.

---

### Executar o playbook do Nginx

```bash
ansible-playbook playbooks/nginx.yml
```

Este playbook:

* Atualiza o cache de pacotes
* Instala o Nginx
* Garante que o serviço esteja ativo e habilitado

---

## 6. Validação do laboratório

### Testar o acesso HTTP

```bash
curl http://192.168.56.10
curl http://192.168.56.11
```

O retorno esperado é a página padrão do Nginx em ambas as máquinas.

## 7. Lidar com o encerramento das máquinas:
### Desligar as máquinas:
```bash
vagrant halt
```

Ou individualmente:
```bash
vagrant halt server1
vagrant halt server2
```

✔️ As VMs ficam desligadas, mas continuam existindo.

### Suspender as VMs (salva estado na memória e permite retomar exatamente de onde parou):
```bash
vagrant suspend
```

Para voltar:
```bash
vagrant resume
```

### Destruir as VMs (apaga tudo):
```bash
vagrant destroy
```

Máquina por máquina:
```bash
vagrant destroy server1
```

### Ciclo padrão para o laboratório:
```bash
vagrant up
ansible-playbook playbooks/nginx.yml
vagrant destroy -f
```

---

Este laboratório serve como base sólida para evolução em automação e infraestrutura como código.
