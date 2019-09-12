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
# internal SteamOS repo
deb http://repo.steampowered.com/steamos brewmaster main contrib non-free
deb-src http://repo.steampowered.com/steamos brewmaster main contrib non-free

deb http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free
deb-src http://cdn-fastly.deb.debian.org/debian/ jessie main contrib non-free

deb http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://security.debian.org/ jessie/updates main contrib non-free

# deb http://repo.steampowered.com/steamos clockwerk main contrib non-free                                             $deb-src http://repo.steampowered.com/steamos clockwerk main contrib non-free

deb http://repo.steampowered.com/steamos clockwerk_beta main contrib non-free
deb-src http://repo.steampowered.com/steamos clockwerk_beta main contrib non-free
```