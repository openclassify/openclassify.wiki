# Installation

installing openclassify on windows docker desktop

## 1. Docker Desktop on Windows

Download docker desktop ([Download](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe))

install docker desktop according to [Install Docker Desktop on Windows](https://docs.docker.com/desktop/windows/install/)

when you installed docker desktop successfully. restart windows

## 2. Install WSL2 on Windows

You need to download [WSL2 Linux kernel update package for x64 machines](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

follow steps 4 and 5 of this [Docs](https://docs.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)

after you installed and updated WSL2 Linux kernel successfully. restart docker desktop.

it should run without error.

## 3. Install ubuntu 20.04 LTS on Windows

open Mircosoft Store on your Windows

in the Windows Store search for ``Ubuntu 20.04.4 LTS``


![image](https://user-images.githubusercontent.com/100101497/172398329-c377a444-ae54-4cbe-bbe2-61d87349893d.png)

Download Ubuntu 20.04.4 LTS and install it on the windows store

open it

It will start installing ubuntu on your windows and ask for a username and password, so set username and password.

## 4. Docker Desktop, WSL2, and ubuntu configuration

open docker desktop and go to ``Settings`` then go to ``General`` tab and set options same as below:

![image](https://user-images.githubusercontent.com/100101497/172401622-9907311a-dbc6-4dcb-8a0d-dc8ba3a4fb8b.png)

go to ``Resources`` and ``WSL INTEGRATION`` tab and set options like below:

![image](https://user-images.githubusercontent.com/100101497/172402503-baf9befb-e547-452d-9894-fc9884d0bbd5.png)

Click on ``Apply & restart`` button


## 5. Set WSL as Phpstorm terminal

Open Phpstorm and go to File > Settings...

![image](https://user-images.githubusercontent.com/100101497/172404195-c9185467-3500-4128-aa4e-6013be8c9f6a.png)

then go to tools > terminal

in the application settings open select box and select `` wsl.exe --distribution Ubuntu-20.04 `` like below:

![image](https://user-images.githubusercontent.com/100101497/172405113-9549800e-61d7-4299-9dd4-40d94e369a82.png)

click OK.

## 6. Install php7.4 on the WSL Ubunutu-20.04

open Ubunutu-20.04 on Windows

run ``` sudo apt update -y && sudo apt-get update -y ```

run ``` sudo apt-get install php libapache2-mod-php php-dev php-zip php-curl php-pear php-mbstring php-mysql php-gd php-xml curl -y ```

run ``` PHP -v ```
you should see something like this: 

![image](https://user-images.githubusercontent.com/100101497/172407097-64c25128-32d2-4eb6-9fe0-57a84cf33692.png)

try ```composer --version``` if it does not install so install it from [HERE](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-20-04)

## 7. Setting up GitHub SSH Key
on Ubuntu 20.04

run ``` ssh-keygen -t ed25519 -C "openclassify" ```
note: you can replace openclassify with anything you want it is a comment for your ssh key.

![image](https://user-images.githubusercontent.com/100101497/172409127-0d97bec7-5258-4b27-9f50-74be4fdf82c0.png)

press ENTER

![image](https://user-images.githubusercontent.com/100101497/172409481-e92a3d97-5006-4f32-95d6-5d1ebb745ec1.png)

you do not need passphrase so press ENTER
press ENTER again

![image](https://user-images.githubusercontent.com/100101497/172409913-e791162b-a337-42ab-87fb-df7afdf825ac.png)


access to your ssh key by

``` cd ~```

``` cat ./ssh/id_ed25519.pub ```
copy your ssh key then open your github account

go to settings

![image](https://user-images.githubusercontent.com/100101497/172410516-d49daf50-f385-4874-b54a-cb71f205db63.png)

go to SSH and GPG keys

![image](https://user-images.githubusercontent.com/100101497/172410767-7108f9f7-2234-4372-87ca-39e9c7342698.png)

click on new SSH key

![image](https://user-images.githubusercontent.com/100101497/172411084-5c1b2920-dd20-43bd-a3b7-e1de434c60a0.png)

paste your key in the key input and then click on ```add ssh key``` button

![image](https://user-images.githubusercontent.com/100101497/172411387-288a57e3-b6e4-486b-95ce-cc827b7959dc.png)

open ubuntu wsl
and run
``` ssh -T git@github.com ```

you should see something like this: 

![image](https://user-images.githubusercontent.com/100101497/172412425-f64c9685-5f10-4af6-bbd5-3c2d0d0888b4.png)

## 8. Install openclassify

open ubuntu

run ``` cd ~ ```

run ``` git clone git@github.com:openclassify/openclassify.git ```

run ``` cd  openclassify ```

run ``` git config core.fileMode false ```

run ``` composer install ```

run ``` composer require laravel/sail --dev ```

in ``config/app.php`` in ``providers`` add this line:

``` \Laravel\Sail\SailServiceProvider::class, ```

run ``` mv .env-sail .env ```

run ``` alias sail="./bin/sail" ```

run ``` sail build --no-cache ```

run ``` sail up -d ```

run ``` sail artisan install --ready ```

openclassify installed

### admin panel:

http://localhost/admin

username: admin@example.com

password: admin

### phpmyadmin:

http://localhost:88888

username: root

you can change this username and password in the .env file before running ``sail up -d`` command


### Important: All php artisan <artisan command> command must run like ```sail artisan <artisan command>```

### run composer with sail: ``` sail composer <command> ```

***DON'T RUN COMMANDS WITHOUT SAIL***


Access to project on Windows

in File Explorer on Windows

``` \\wsl$\Ubuntu-20.04\home\{USER}\openclassify ```

replace {USER} with your WSL ubuntu-20.04 username

also, you can open from this address in the Phpstorm or any IDE

