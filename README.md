# Lab Vagrant e Ansible

lsmod | grep kvm

sudo apt update

sudo apt install virtualbox

wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main


sudo apt update

sudo apt install vagrant

vagrant --version
# Vagrant 2.4.9


Para criar o arquivo:

vim Vagrantfile


Arquivo:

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


vagrant up

Para entrar nos servidores:
vagrant ssh server1
vagrant ssh server2



sudo apt install -y ansible

ansible --version
# ansible [core 2.16.3]

mkdir -p ansible/{inventories,playbooks,roles}

touch ansible/ansible.cfg

Estrutura do vagrant:
.
├── Vagrantfile
└── ansible
    ├── ansible.cfg
    ├── inventories
    │   └── hosts.ini
    └── playbooks
        └── nginx.yml

Rodar no diretório do Ansible:
cd ansible
ansible-playbook playbooks/nginx.yml

Para testar os resultados:

curl http://192.168.56.10
curl http://192.168.56.11

