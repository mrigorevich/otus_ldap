# -*- mode: ruby -*-
# vi: set ft=ruby :

MACHINES = {
  # :ansible => {
        # :box_name => "ubuntu/jammy64",
        # :vm_name => "ansible",
        # :net => [
          # { :ip => "192.168.56.10", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" }
                # ]
  # },
  :ipa => {
        :box_name => "almalinux/9",
        :vm_name => "ipa.otus.lan",
        :net => [
          { :ip => "192.168.56.20", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :ip => "192.168.57.10", :adapter => 3, :netmask => "255.255.255.0" }
                ]
  },
  :client1 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "client1.otus.lan",
        :net => [
          { :ip => "192.168.56.21", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :ip => "192.168.57.11", :adapter => 3, :netmask => "255.255.255.0" }
                ]
  },
  :client2 => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "client2.otus.lan",
        :net => [
          { :ip => "192.168.56.22", :adapter => 2, :virtualbox__intnet => "ansible_mgmt" },
          { :ip => "192.168.57.12", :adapter => 3, :netmask => "255.255.255.0" }
                ]
  },

}
Vagrant.configure(2) do |config|
  config.vm.box_check_update = false
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
	  box.vm.box_architecture = "amd64" if boxconfig[:box_name] == "almalinux/9"
      box.vm.hostname = boxconfig[:vm_name]
      box.vm.synced_folder "./shared", "/home/vagrant/shared", # пробрасываем в ВМ каталог с хоста
          owner: "vagrant", 
          group: "vagrant"
      if boxconfig[:vm_name] == "ipa.otus.lan"
	    box.vm.provider "virtualbox" do |v|
          v.memory = 3072
          v.cpus = 2
		end
	  else
	  box.vm.provider "virtualbox" do |v|
        v.memory = 512
        v.cpus = 1
       end
	  end
	  if boxconfig[:vm_name] == "ansible"
        box.vm.provision "shell", inline: <<-SHELL
          apt-get update
          apt-get install -y software-properties-common
          add-apt-repository --yes --update ppa:ansible/ansible
          apt-get install -y ansible openssh-client git
        SHELL
      end
      boxconfig[:net].each do |ipconf|
		box.vm.network("private_network", **ipconf)
      end

      if boxconfig.key?(:public)
        box.vm.network "public_network", boxconfig[:public]
      end
		box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
      SHELL
    end
  end

end
