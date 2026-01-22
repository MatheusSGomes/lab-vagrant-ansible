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

