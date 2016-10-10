# 협회 홈페이지 서버 정보

## Server architecture

- CentOS release 6.8 (Final)

## Storage space
- As of 2016.10.10

| Filesystem | 1K-blocks | Used | Available | Use% | Mounted on |
|------------|-------|---|---|---|----|
| /dev/mapper/VolGroup-lv_root       |   51475068    |  8238036 |  40615592 | 17%  |  /  |
|      tmpfs      |    943552    | 72  |  943480 |  1% |  /dev/shm  |
|      /dev/sda1      |   487652    | 66400  | 395652  | 15%  |  /boot  |
| /dev/mapper/VolGroup-lv_home | 251420436 |  60584 | 238581768 | 1%  | /home |

## Package manager
- Yum Version: 3.2.29

## Installed packages
- git version 2.10.0
- ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-linux]
- rvm 1.27.0 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]
- jekyll 3.3.0
- Python 2.6.6 (r266:84292, Aug 18 2016, 15:13:37) [GCC 4.4.7 20120313 (Red Hat 4.4.7-17)] on linux2



## Misc.
본 서버는 교내에 위치해 있고 협회가 공식성을 띠는 만큼, 보안 정책에 의하여 교내 인터넷망을 통해서만 SSH 접속이 가능합니다.