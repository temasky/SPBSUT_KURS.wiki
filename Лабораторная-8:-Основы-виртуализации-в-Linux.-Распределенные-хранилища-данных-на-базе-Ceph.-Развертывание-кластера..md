Ceph — свободная программная объектная сеть хранения (англ. object storage), обеспечивающая как файловый, так и блочный интерфейсы доступа. Может использоваться на системах, состоящих как из нескольких Linux-машин, так и из тысяч узлов, известно об эксплуатации систем на Ceph размером в сотни петабайт (в Yahoo!); встроенные механизмы продублированной репликации данных обеспечивают высокую живучесть системы, при добавлении или удалении новых узлов массив данных автоматически перебалансируется с учётом изменений.

В отличие от таких распределённых файловых систем, как GFS, OCFS2 и GPFS, в Ceph обработка данных и метаданных разделена на различные группы узлов в кластере, примерно как это сделано в Lustre, с тем различием, что обработка производится на уровне пользователя, не требуя никакой особой поддержки от ядра операционных систем узлов. Ceph может работать поверх блочных устройств, или используя существующую файловую систему узла, в том числе - внутри одного файла.

Изначально спроектирована Сейджем Уэйлом (англ. Sage Weil) в 2007 году в докторской диссертации, в дальнейшем к созданию системы подключились другие разработчики. С целью развития и коммерциализации системы Уэйл в 2012 году основал фирму Inktank, в 2014 году компания была поглощена корпорацией Red Hat (к этому момент уже обладавшей активами другой свободной объектной программной системы хранения — GlusterFS).

## Требования к кластеру
Для развертывания ceph будем использовать утилиту `ceph-deploy`. С помощью неё можно легко сделать все, что нам нужно: установить сам ceph, добавить OSD, мониторы и прочее. Для того, чтобы иметь возможность использовать ceph-deploy, а также для корректной работы ceph нужно выполнить ряд требований, а именно:
1. Настоить синхронизацию времмени (Chrony)  
2. Дописать `/etc/hosts`  
3. Обеспечить беспарольный доступ ко всем узлам кластера с узла, на котором установлен ceph-deploy (в том числе и к самому себе, если этот узел предполагается подключить к кластеру) по ssh.  
4. Обеспечить беспарольный root доступ пользователю, от имени которого предпрлагается запускать ceph-deploy на всех узлах (/etc/sudoerc.d/)  
5. Настроить firewall  
6. Настроить Selinux (Мы его просто отключим)

Давайте пройдем все пункты по порядку (если рядом с коммандой указано all, значит её нужно выполнять на всех узлах; если one, значит только на том, где установлен ceph-deploy). 

### Chrony
Установим паект `chrony`:
```
(all) sudo yum install corosync
```

Запустим демон `chronyd`:
```
(all) sudo systemctl enable chronyd
(all) sudo systemctl start chronyd
```
Добавляем серверы ntp в конфиг `/etc/chrony/chrony.conf` (all)
```
server XXX.XXX.XXX.XXX iburst
```
Перезагружаем chronyd:
```
(all) sudo systemctl restart chronyd
```

### /etc/hosts
Заходим в файл `/etc/hosts` (`sudo vi /etc/hosts`) и присваиваем все узлам кластера имена (all):
```
XXX.XXX.XXX.XXX node1
XXX.XXX.XXX.XXX node2
XXX.XXX.XXX.XXX node3
...
```
### Настройка ssh
Для начала создаем ключ:
```
(one) ssh-keygen
```
Ключ создаем от пользователя cephadmin (если пользователя нет, его слеует создать, и добавить в группу wheel)

После раздаем ключ на все узлы (включая этот же узел)
```
(one) ssh-copy-id node1
(one) ssh-copy-id node2
(one) ssh-copy-id node3
...
```


### sudoerc
Для того, чтобы выполнять команды с sudo без пароля, нужно добавить следующую строку в файл `/etc/sudoerc.d/cephadmin` (all):
```
cephadmin ALL = (ALL:ALL) NOPASSWD:ALL
```

### Настройка firewall
Ceph для кластерного взаимодействия требуется открыть некоторые порты, а именно: 6789/tcp, 6800-7100/tcp, 3300/tcp (если вы устанавливаете версию nautilus).
После нужно обновить таблицы.
```
(all) sudo firewall-cmd --permanent --add-port=6789/tcp
(all) sudo firewall-cmd --permanent --add-port=6800-7100/tcp
(all) sudo firewall-cmd --permanent --add-port=3300/tcp
(all) sudo firewall-cmd --reload
```

### Отключение Selinux
Заходим в файл `/etc/selinux/config`:
```
(all) sudo vi /etc/selinux/config
```
И устанавливаем параметр `SELINUX=disabled`

Можно приступать к установке ceph-deploy и развертыванию кластера.

## Ceph-deploy
### Установка
Заходим на сайт `http://download.ceph.com/`. Там можно взять последние версии ceph-deploy, и не только. Нас интересует файл `http://download.ceph.com/rpm-nautilus/el7/noarch/ceph-deploy-2.0.1-0.noarch.rpm`.
Удостовертесь, что это последная версия ceph-deploy.
Устонавливаем репозиторий:
```
(one) sudo yum install http://download.ceph.com/rpm-nautilus/el7/noarch/ceph-deploy-2.0.1-0.noarch.rpm
```
После ставим два пакеты - сам ceph-deploy, а также python-setuptools:
```
sudo yum install python-setuptools ceph-deploy
```
Проверяем версию ceph-deploy
```
(one) ceph-deploy --version
```
### Развертывание кластера ceph
Создадим новый кластер:
```
(one) ceph-deploy new --public-network {public-network-addres} --cluster-network {cluster-network-addres} node1 node2 node3
```
Теперь установим пакеты ceph
```
(one) ceph-deploy install --release nautilus node1 node2 node3
```
Проверяем версию Ceph
```
(all) sudo ceph -v
```
### Настройка кластера ceph
Для начала давайте раздадим ceph.conf на все узлы
```
(one) ceph-deploy admin node1 node2 node3
```
Устанавливаем мониторы
```
(one) ceph-deploy mon create-initial
```
Теперь нужно узнать, какие диски будут использоваться для OSD.
```
(all) sudo fdisk -l
```
У меня это sdb, sdc, sdd на всех узлах. Есть два типа OSD - Bluestore и Filestore. Давайте выберем bluestore. Сначала нужно удалить на всех дисках таблицы разметки (zap), уже затем развернуть на них osd.
```
(one) ceph-deploy disk zap node1:sdb node1:sdc node1:sdd
(one) ceph-deploy disk zap node2:sdb node2:sdc node2:sdd
(one) ceph-deploy disk zap node3:sdb node3:sdc node3:sdd

(one) ceph-deploy disk create node1:sdb node1:sdc node1:sdd
(one) ceph-deploy disk create node2:sdb node2:sdc node2:sdd
(one) ceph-deploy disk create node3:sdb node3:sdc node3:sdd
```
Установим ещё MGR
```
(one) ceph-deploy mgr create node1 node2 node3
```
Проверяем состояние osd и ceph.
```
(one) sudo ceph osd tree
(one) sudo ceph -s
```