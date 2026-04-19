# -*- mode: ruby -*-
# vi: set ft=ruby :

VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|

  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  config.vm.define :gitlab do |machine1|
    machine1.vm.box = "cloud-image/ubuntu-24.04"
    machine1.vm.boot_timeout = 3600
    machine1.vm.hostname = "gitlab.local"
    machine1.vm.network "forwarded_port", guest: 80, host: 8080
    machine1.vm.network "forwarded_port", guest: 22, host: 8022
    machine1.vm.network "private_network", ip: "192.168.33.44"
    machine1.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: [".git/"]
    machine1.vm.disk :disk, size: "100GB", primary: true
    machine1.vm.provider "virtualbox" do |vb|
      vb.name = "gitlab-server"
      vb.cpus = 2
      vb.memory = "3072"   # 4096를 3072로 줄임
    end
    machine1.vm.provision "shell", inline: <<-SHELL
      sudo apt-get update
      sudo apt-get install -y curl openssh-server ca-certificates
      debconf-set-selections <<< "postfix postfix/mailname string $HOSTNAME"
      debconf-set-selections <<< "postfix postfix/main_mailer_type string 'Internet Site'"
      DEBIAN_FRONTEND=noninteractive sudo apt-get install -y postfix
      if [ ! -e /vagrant/gitlab-ce.deb ]; then
        wget --content-disposition -O /vagrant/gitlab-ce.deb \
          https://packages.gitlab.com/gitlab/gitlab-ce/packages/ubuntu/noble/gitlab-ce_18.8.5-ce.0_amd64.deb/download.deb
      fi
      sudo dpkg -i /vagrant/gitlab-ce.deb
      sudo gitlab-ctl reconfigure
    SHELL
  end

  config.vm.define :runner do |machine2|
    machine2.vm.box = "cloud-image/ubuntu-24.04"
    machine2.vm.boot_timeout = 3600
    machine2.vm.hostname = "runner.local"
    machine2.vm.network "forwarded_port", guest: 80, host: 8081
    machine2.vm.network "forwarded_port", guest: 22, host: 8023
    machine2.vm.network "private_network", ip: "192.168.33.45"
    machine2.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: [".git/"]
    machine2.vm.disk :disk, size: "50GB", primary: true
    machine2.vm.provider "virtualbox" do |vb|
      vb.name = "gitlab-runner"
      vb.cpus = 1
      vb.memory = "1024"  # 2048에서 줄임
    end
    machine2.vm.provision "shell", inline: <<-SHELL
      sudo apt-get update
      sudo apt-get install -y curl openssh-server ca-certificates
      debconf-set-selections <<< "postfix postfix/mailname string $HOSTNAME"
      debconf-set-selections <<< "postfix postfix/main_mailer_type string 'Internet Site'"
      DEBIAN_FRONTEND=noninteractive sudo apt-get install -y postfix
      sudo curl -L --output /usr/local/bin/gitlab-runner \
        https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64
      sudo chmod +x /usr/local/bin/gitlab-runner
      sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash
      sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
      sudo gitlab-runner start
    SHELL
  end

end