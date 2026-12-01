
# Лабораторна робота №8
# Група: КІ-406
# Варіант: 4

# Версія формату конфігурації Vagrant
Vagrant.configure("2") do |config|

  # Образ операційної системи за варіантом
  config.vm.box = "bento/ubuntu-22.04"

  # Мережеве ім'я віртуальної машини
  config.vm.hostname = "lab8-vm"

  # Перенаправлення порту вебсервера
  # Доступ дозволено лише з локального комп'ютера
  config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"

  # Спільна папка хоста та гостьової ОС
  config.vm.synced_folder ".", "/vagrant"

  # Налаштування провайдера VirtualBox
  config.vm.provider "virtualbox" do |vb|

    # Назва віртуальної машини
    vb.name = "lab8-vm"

    # Обсяг оперативної пам'яті в МБ
    vb.memory = 1024

    # Кількість віртуальних процесорів
    vb.cpus = 1
  end

  # Автоматичне встановлення вебсервера Nginx
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y nginx
    systemctl enable --now nginx
  SHELL
end
