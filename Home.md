`sudo nano /etc/apt/sources.list`

> append
```
deb http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free
deb-src http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free

deb http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://security.debian.org/ jessie/updates main contrib non-free
```
> advanced
```
deb http://repo.steampowered.com/steamos clockwerk main contrib non-free
deb-src http://repo.steampowered.com/steamos clockwerk main contrib non-free

deb [check-valid-until=no] http://archive.debian.org/debian jessie-backports main contrib non-free
deb-src [check-valid-until=no] http://archive.debian.org/debian jessie-backports main contrib non-free
```
`sudo echo "Acquire::Check-Valid-Until false;" | sudo tee -a /etc/apt/apt.conf.d/10-nocheckvalid`

# 171
```
deb http://repo.steampowered.com/steamos brewmaster main contrib non-free
deb-src http://repo.steampowered.com/steamos brewmaster main contrib non-free

deb http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free
deb-src http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free

deb http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://security.debian.org/ jessie/updates main contrib non-free

deb http://repo.steampowered.com/steamos clockwerk main contrib non-free
deb-src http://repo.steampowered.com/steamos clockwerk main contrib non-free

deb http://repo.steampowered.com/steamos clockwerk_beta main contrib non-free
deb-src http://repo.steampowered.com/steamos clockwerk_beta main contrib non-free
```

# New
```
#

# deb cdrom:[SteamOS GNU/Linux 2.0 _Brewmaster_ - Unofficial Multi-architecture i386/amd64 DVD #1 20190422-16:35]/ brewmaster contrib main non-free
# deb cdrom:[SteamOS GNU/Linux 2.0 _Brewmaster_ - Unofficial Multi-architecture i386/amd64 DVD #1 20190422-16:35]/ testing contrib main non-free

#deb cdrom:[SteamOS GNU/Linux 2.0 _Brewmaster_ - Unofficial Multi-architecture i386/amd64 DVD #1 20190422-16:35]/ brewmaster contrib main non-free
#deb cdrom:[SteamOS GNU/Linux 2.0 _Brewmaster_ - Unofficial Multi-architecture i386/amd64 DVD #1 20190422-16:35]/ testing contrib main non-free

## internal SteamOS repo
deb http://repo.steampowered.com/steamos brewmaster main contrib non-free
deb-src http://repo.steampowered.com/steamos brewmaster main contrib non-free

deb http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free
deb-src http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free

deb http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://security.debian.org/ jessie/updates main contrib non-free

deb [check-valid-until=no] http://archive.debian.org/debian jessie-backports main contrib non-free
deb-src [check-valid-until=no] http://archive.debian.org/debian jessie-backports main contrib non-free
```

# Jessie
```
nano /etc/apt/sources.list
FROM JESSIE
deb http://httpredir.debian.org/debian jessie main
deb http://httpredir.debian.org/debian jessie-updates main
deb http://security.debian.org jessie/updates main
TO STRETCH
deb http://httpredir.debian.org/debian stretch main
deb http://httpredir.debian.org/debian stretch-updates main
deb http://security.debian.org stretch/updates main
```