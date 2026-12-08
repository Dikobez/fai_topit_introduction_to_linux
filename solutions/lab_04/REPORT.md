# ПРАКТИЧЕСКАЯ РАБОТА №4

# Подсистема хранения Linux: диски, файловые системы, LVM

# **Цель работы**

Освоить подсистему хранения Linux: блочные устройства, разделы, файловые системы, монтирование и автомонтирование, логические тома LVM (линейные, чередующиеся, зеркальные), снапшоты и восстановление после отказа диска. Развить навыки bash, доработав скрипт инвентаризации так, чтобы он описывал дисковую подсистему системы.

## **Освоение технологий**

### **Часть 1. Подключение диска и монтирование файловой системы**

#### 1. Снимок машины
<img width="1101" height="518" alt="image" src="https://github.com/user-attachments/assets/f85246ae-8318-4d4d-a97b-e5fc45f167dc" />

#### 2. Характеристики диска
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   80G  0 disk
├─sda1   8:1    0   79G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0 1022M  0 part [SWAP]
sdb      8:16   0    2G  0 disk
sr0     11:0    1 1024M  1 rom
512
4194304
```


<img width="640" height="112" alt="image" src="https://github.com/user-attachments/assets/0074cfb3-1e09-4e35-b6fe-edaf1311eb2b" />

#### step 1.3
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   80G  0 disk 
├─sda1   8:1    0   79G  0 part /
├─sda2   8:2    0    1K  0 part 
└─sda5   8:5    0 1022M  0 part [SWAP]
sdb      8:16   0    2G  0 disk 
└─sdb1   8:17   0    1G  0 part 
sr0     11:0    1 1024M  1 rom  
Disk /dev/sdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: A383DF86-404E-498F-9F44-77B2E11D14AC

Device     Start     End Sectors Size Type
/dev/sdb1   2048 2099199 2097152   1G Linux filesystem
```

#### step 1.4
```
/dev/sdb1: UUID="8d1fff46-46c4-41f6-963a-877fc9cfd117" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="c2a866f0-b10a-4d0a-b584-033a6835f7a1"
TARGET     SOURCE    FSTYPE OPTIONS
/mnt/disk1 /dev/sdb1 ext4   rw,relatime
```

#### step 1.5
```
Filesystem      Size  Used Avail Use% Mounted on
udev            463M     0  463M   0% /dev
tmpfs            97M  620K   97M   1% /run
/dev/sda1        78G  5.0G   69G   7% /
tmpfs           484M     0  484M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           484M     0  484M   0% /tmp
tmpfs            97M  8.0K   97M   1% /run/user/1000
tmpfs           1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs            97M  8.0K   97M   1% /run/user/0
/dev/sdb1       974M  284K  906M   1% /mnt/disk1
```

### **Часть 2. Получение информации и изменение параметров файловой системы**

#### step 2.1
```
/dev/sda1
```

#### step 2.2
```
Filesystem magic number:  0xEF53
Filesystem state:         clean
Inode count:              5177344
Block count:              20709120
Reserved block count:     1035456
Free blocks:              18929238
Free inodes:              5117998
Last write time:          Fri Dec  4 21:59:00 2026
Mount count:              27
Block size:               4096
```

#### step 2.3
```
Filesystem      Inodes IUsed   IFree IUse% Mounted on
/dev/sda1      5177344 59349 5117995    2% /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        78G  5.0G   69G   7% /
```

#### step 2.4
```
Block count:              262144
Reserved block count:     13107
Block size:               4096
Reserved GDT blocks:      127
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group root)
Setting reserved blocks percentage to 1% (2621 blocks)
Block count:              262144
Reserved block count:     2621
Block size:               4096
Reserved GDT blocks:      127
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group root)
```

### **Часть 3. Изменение размера раздела и файловой системы**

#### 3.3
<img width="720" height="822" alt="image" src="https://github.com/user-attachments/assets/2d797a70-6e63-4287-9246-572efc21110a" />

#### step 3.1
```
Disk /dev/sdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: A383DF86-404E-498F-9F44-77B2E11D14AC

Device     Start     End Sectors Size Type
/dev/sdb1   2048 2099199 2097152   1G Linux filesystem
Filesystem      Size  Used Avail Use% Mounted on
udev            463M     0  463M   0% /dev
tmpfs            97M  624K   97M   1% /run
/dev/sda1        78G  5.0G   69G   7% /
tmpfs           484M     0  484M   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           484M     0  484M   0% /tmp
tmpfs            97M  8.0K   97M   1% /run/user/1000
tmpfs           1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs            97M  8.0K   97M   1% /run/user/0
```

#### step 3.2
```
Disk /dev/sdb: 2 GiB, 2147483648 bytes, 4194304 sectors
Disk model: VBOX HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: A383DF86-404E-498F-9F44-77B2E11D14AC

Device     Start     End Sectors Size Type
/dev/sdb1   2048 4192255 4190208   2G Linux filesystem
```

#### step 3.3
```
e2fsck 1.47.2 (1-Jan-2025)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/sdb1: 13/65536 files (0.0% non-contiguous), 13020/262144 blocks
```

#### step 3.4
```
resize2fs 1.47.2 (1-Jan-2025)
Resizing the filesystem on /dev/sdb1 to 523776 (4k) blocks.
The filesystem on /dev/sdb1 is now 523776 (4k) blocks long.
```

#### step 3.5
```
message from part 1
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb1       2.0G  284K  1.9G   1% /mnt/disk1
```

### **Часть 4. Логические тома LVM**

#### 4.1
<img width="1120" height="526" alt="image" src="https://github.com/user-attachments/assets/d16183e2-4197-4d36-b47f-8a61b2d1ba04" />
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   80G  0 disk 
├─sda1   8:1    0   79G  0 part /
├─sda2   8:2    0    1K  0 part 
└─sda5   8:5    0 1022M  0 part [SWAP]
sdb      8:16   0    2G  0 disk 
└─sdb1   8:17   0    2G  0 part 
sdc      8:32   0    2G  0 disk 
sdd      8:48   0    2G  0 disk 
sde      8:64   0    2G  0 disk 
sdf      8:80   0    2G  0 disk 
sdg      8:96   0    2G  0 disk 
sdh      8:112  0    2G  0 disk 
sdi      8:128  0    2G  0 disk 
sr0     11:0    1 1024M  1 rom  
```

#### 4.2 - вывод в report_lab4.txt

#### 4.4
<img width="1017" height="307" alt="image" src="https://github.com/user-attachments/assets/f2f96a3d-5dc5-417a-8ddb-c82c2bcf9822" />

```
physical extent:  PE Size               4.00 MiB
```

<img width="1001" height="353" alt="image" src="https://github.com/user-attachments/assets/e2eeb189-da5f-4c3b-b384-74e535e77bbe" />

```
  --- Volume group ---
  VG Name               gr01
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  2
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                1
  Open LV               0
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               3.99 GiB
  PE Size               4.00 MiB
  Total PE              1022
  Alloc PE / Size       768 / 3.00 GiB
  Free  PE / Size       254 / 1016.00 MiB
  VG UUID               oFEUvd-GCMF-5H7x-21Kc-GzGd-zNe8-Lr47uY
```

#### 4.5
<img width="1331" height="486" alt="image" src="https://github.com/user-attachments/assets/a99b42f6-b1b8-4807-9643-2268b4ab185f" />

```
  --- Volume group ---
  VG Name               gr02
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  2
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                1
  Open LV               1
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               3.99 GiB
  PE Size               4.00 MiB
  Total PE              1022
  Alloc PE / Size       1022 / 3.99 GiB
  Free  PE / Size       0 / 0   
  VG UUID               iyt5vl-vnW8-jY77-R8eA-sqlK-vcu0-075zyY
```

#### 4.6
<img width="1362" height="751" alt="image" src="https://github.com/user-attachments/assets/6dc15a84-e4e1-47d3-b488-3e13949e9296" />

```
  --- Volume group ---
  VG Name               gr03
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  3
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                1
  Open LV               1
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               3.99 GiB
  PE Size               4.00 MiB
  Total PE              1022
  Alloc PE / Size       514 / <2.01 GiB
  Free  PE / Size       508 / 1.98 GiB
  VG UUID               YQh8Jz-o81h-yUKG-U4k3-2bF1-ojRk-UFiJVE
```

#### 4.7 - вывод в report_lab4.txt

#### 4.8
<img width="1404" height="447" alt="image" src="https://github.com/user-attachments/assets/e44f235b-6855-487a-b16b-74bd19f9b25b" />

  <img width="1317" height="334" alt="image" src="https://github.com/user-attachments/assets/759e6ae1-24a6-4344-905e-5392cc9fe122" />

**размер тома увеличился на 1 ГБ**

```
NAME           MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
gr01-lv_linear 254:0    0   3G  0 lvm  /mnt/vol1
  LV        VG   Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv_linear gr01 -wi-ao---- 3.00g                                                    
Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear  2.9G  792K  2.8G   1% /mnt/vol1
NAME           MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
gr01-lv_linear 254:0    0   4G  0 lvm  /mnt/vol1
  LV        VG   Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv_linear gr01 -wi-ao---- 4.00g                                                    
Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear  3.9G  792K  3.7G   1% /mnt/vol1
  VG   #PV #LV #SN Attr   VSize  VFree 
  gr01   3   1   0 wz--n- <5.99g <1.99g
  gr02   2   1   0 wz--n-  3.99g     0 
  gr03   2   1   0 wz--n-  3.99g  1.98g
  ```

#### 4.9
<img width="737" height="117" alt="image" src="https://github.com/user-attachments/assets/81e7ca66-9f73-445c-b41b-a9cce2f3a799" />

### **Часть 5. Автоматическое монтирование**

#### 5.1
<img width="922" height="459" alt="image" src="https://github.com/user-attachments/assets/d9a4f88d-67bd-43f4-835a-e8e0c5011458" />


#### 5.2

#### 5.3
двойной вывод из-за проверки монтирования томов

```
TARGET    SOURCE                     FSTYPE OPTIONS
/mnt/vol1 /dev/mapper/gr01-lv_linear ext4   rw,relatime
/mnt/vol1 /dev/mapper/gr01-lv_linear ext4   rw,relatime
TARGET    SOURCE                     FSTYPE OPTIONS
/mnt/vol2 /dev/mapper/gr02-lv_stripe ext4   rw,relatime,stripe=32
TARGET    SOURCE                     FSTYPE OPTIONS
/mnt/vol3 /dev/mapper/gr03-lv_mirror ext4   rw,relatime

Filesystem                  Size  Used Avail Use% Mounted on
/dev/mapper/gr01-lv_linear  3.9G  796K  3.7G   1% /mnt/vol1
/dev/mapper/gr02-lv_stripe  3.9G  1.1M  3.7G   1% /mnt/vol2
/dev/mapper/gr03-lv_mirror  974M  280K  906M   1% /mnt/vol3
```


### **Часть 6. Отказоустойчивость и снапшоты**
#### Сценарий А. Авария диска в зеркале

##### 6.A.3
убрали диск6 добавили диск8
<img width="1122" height="624" alt="image" src="https://github.com/user-attachments/assets/5a2fcce6-4f53-44e1-bd24-a1fb0d3e3040" />

##### 6.A.7
<img width="843" height="508" alt="image" src="https://github.com/user-attachments/assets/c6eed39b-b58c-4f94-8b3d-b1370cc484be" />

##### 6.А.8
<img width="1400" height="732" alt="image" src="https://github.com/user-attachments/assets/ab86081e-893a-4cd0-a61e-3035d128c040" />

##### 6.A.9

```
21:29:03 root ~ $ lvs -a -o name,copy_percent,devices gr03
File descriptor 25 (/home/myuser/.vscode-server/data/logs/20261205T211242/remoteagent.log) leaked on lvs invocation. Parent PID 1201: -bash
File descriptor 26 (/home/myuser/.vscode-server/data/logs/20261205T211242/remoteTelemetry.log) leaked on lvs invocation. Parent PID 1201: -bash
File descriptor 29 (/home/myuser/.vscode-server/data/logs/20261205T211242/mcpGateway.log) leaked on lvs invocation. Parent PID 1201: -bash
  LV                   Cpy%Sync Devices                                    
  lv_mirror            100.00   lv_mirror_rimage_0(0),lv_mirror_rimage_1(0)
  [lv_mirror_rimage_0]          /dev/sdf1(1)                               
  [lv_mirror_rimage_1]          /dev/sdg1(1)                               
  [lv_mirror_rmeta_0]           /dev/sdf1(0)                               
  [lv_mirror_rmeta_1]           /dev/sdg1(0)     
```


#### Сценарий Б. Резервная копия активно изменяемых данных - вывод в report_lab4.txt


## **Доработка скрипта инвентаризации**
### **Часть 7. Описание дисковой подсистемы в скрипте инвентаризации**
#### проверка скрипта - в логе две записи на 2 запуска:
<img width="1062" height="289" alt="image_2026-12-07_22-17-04" src="https://github.com/user-attachments/assets/cbb2b182-bdc6-466d-ad23-5531e97f127b" />

#### откат на ранний снапшот без LVM и проверка скрипта:
<img width="771" height="154" alt="image_2026-12-09_00-03-48" src="https://github.com/user-attachments/assets/f3709c51-1ad8-4d91-bc93-0bddeeb54390" />

#### запуск скрипта пользователем без sudo прав и проверка отсутствия временных файлов:
<img width="771" height="154" alt="image_2026-12-09_00-03-48" src="https://github.com/user-attachments/assets/f159b25b-e4e3-467c-8974-f3d4bda0c99f" />


### **Вопросы и задания**

#### 1. Что такое inode? Какие поля он содержит в ext4?
Inode - индексный дескриптор - карточка файла или каталога на диске. В ней хранятся свойства объекта и адреса блоков, где лежат сами данные но не хранится имя файла (оно лежит в каталоге и ссылается на номер inode).
В ext4 в inode входят:
* тип объекта и права доступа
* владелец и группа
* размер файла в байтах
* метки времени (создания, изменения содержимого, изменения свойств, доступа)
* счётчик жёстких ссылок (сколько имён ведут на этот inode)
* указатели на блоки данных на диске (в ext4 для этого используются экстенты - непрерывные участки блоков).


#### 2. В Части 2 вы определили число блоков. Что такое блок в этом случае и чем он отличается от сектора диска?
Блок файловой системы (в ext4 обычно 4Кб) - это минимальная порция данных, которой оперирует сама файловая система при чтении и записи файлов.
Отличие от сектора:
* сектор - физическая единицв самого диска (`blockdev --getss` / `--getsz`)
* блок - логическая единицв файловой системы (`tune2fs -l`),  как правило крупнее сектора и объединяет сразу несколько секторов. За счет более крупных блоков файловой системе легче отслеживать большие файлы и работать быстрее.

#### 3. Как вы увеличили раздел в Части 3? Какие команды использовали? В чём состояла суть выполненных действий и почему порядок действий важен?
Сначала размонтировал `/mnt/disk1` (`umount`) и посмотрел текущие гранциы раздела (`fdisk -l /dev/sdb`, `df -h`). В fdisk удалил старый раздел (`d`) и создал вместо него новый (`n`), с тем же начальным сектором (`2048`), но до конца диска (на все 2ГБ) не удаляя сигнатуру ФС (`N`), и сохранил таблицу разделов (`w`). Затем проверили файловую систему (`e2fsck -f /de/sdb1`), растянул саму `ext4` на весь выросший раздел (`resize2fs /dev/sdb1`), смонтировал обратно (`mount /dev/sdb1 /mnt/disk1`) и проверил файл и размер (`df -h`).

Суть: сначала расширил раздел на диске, а потом растянул внутри него ФС, чтобы она увидела новое место 

Порядок важен, потому что:
  1. Сначала нужно отмонтировать раздел и не сдвинуть начальный сектор при пересоздании, иначе ФС окажется не там, где ее ждет система, так можно потерять данные
  2. Сначала надо расширить разде, а потом с `resize2fs` увеличить ФС - наоборот сделать нельзя, потому что файловой системе еще некуда расти.
  3. Проверку `e2fsck -f` делают до изменения размера, чтобы работать со здоровой ФС

#### 4. Почему лучше указывать в fstab UUID или имя LVM-тома, а не /dev/sdX? Для чего нужна опция nofail?
Имена вида `/dev/sdX` назначаются при загрузке системы и могут поменяться, если добавить новый диск или изменить порядок подключения. `UUID` - уникальный идентификатор самой ФС, а имя LVM-тома привязано к конкретному логическому тому, а не имени диска.
<img width="922" height="459" alt="Снимок экрана 2026-12-05 145745" src="https://github.com/user-attachments/assets/6ec83cbc-5ee4-4dc5-ab72-0a728985967c" />

Опция `nofail` говорит системе, что если устройство не готово или не смонтировалось при старте, то не надо блокировать загрузуку и уводить систему в аварийный режим. Эта функция полезна до доп дисков и сетевых или вснешних томов.

#### 5. Чем различаются линейный, чередующийся и зеркальный тома? Для каждого укажите, что произойдёт при отказе одного диска.
* Линейный том (`linear`) - диски идут последовательно: сначала заполняется 1, потом второй и тд. При отказе 1 диска теряются данные, которые лежали именно на нем, если том затронул этот диск, то часть данных/ФС пострадает.
* Чередующийся том (`striped`) - данные режутся на полосы и раскладываются по нескольким дискам параллельно, что ускоряет чтение и запись. При отказе 1 диска том ломается целиком, потому что часть полос данных пропадает и файл не собрать.
* Зеркальный том (`raid1`) - данные одновременно записываются копией на два диска. При отказе 1 из них, том продолжает работать на втором диске без потери данныз, а после замены диска зеркало можно восстановить.  

#### 6. Предположим, вы хотите расширить том lv_stripe из Части 4 ещё одним диском с единственным разделом. Получится ли это? Почему нет и что для этого нужно?
Просто добавить 1 диск и расширить lv_stripe на него не получится.
Так как том том был создан с чередованием на 2 диска (-i  2), LVM ожидает что полосы данных распределятся парами по двум дискам одновременно. Одному новому диску не скем образовывать парув рамках того же чередования на 2 полосы.
Чтобы расширить том, можно добавить диски кратно числу полос, либо перенести на том с другими параметрами, если нужно изменить схему. 

#### 7. Почему при расширении тома в Части 4 не потребовалось размонтировать ФС, а при изменении раздела в Части 3 потребовалось (для безопасной работы)?
* В части 4 мы увеличивали логический том LVM (lvextend -r) с помощью драйвера device-mapper - linux умеет безопасно наращивать размер тома и ФС ext4 поверхнего на ходу, пока ФС не занята критическими операциями.
* В части 3 мы меняли таблицу разделов на самом диске (fdisk удалял и пересоздавал запись о разделе). Пока ФС смонтирована, ядро и процессы активно используют устройство, и изменение граниу раздела на живом смонтированном диске легко приводит к рассинхронизации или повреждении ФС.

#### 8. Вы создали снапшот в 1 ГБ для тома большего объёма, и его хватило. Почему? Что произойдёт, если снапшот заполнится?
Снапшот в LVM работает по принципу copy-on-write (копирование при записи), он не копирует сразу весь том целиком. Место в снапшоте тратится только когда в исходном томе меняются старые данные - перед перезаписью старый блок копируется в снапшот. Поэтому если в исходном томе поменялось меньше 1 ГБ данных за время жизни снапшота, то 1 ГБ хватит.

Если снапшот заполнится, LVM переведёт его в невалидное состояние, чтобы не испортить исходный том - пользоваться таким снапшотом для восстановления уже не получится, его придётся удалить.

#### 9. Отличались ли файлы в снапшоте и в оригинале в Части 6? Почему?
Да, в файле `live.txt` в снапшоте и на исходном томе могло быть разное количество строк (в оригинале строк могло стать больше). Это происходит, потому что снапшот показывает состояние данных на момент его создания (а фоновый цикл записи может успеть дописать новые строки в исходный файл уже после снятия снапшота). Новые записи в исходном томе не попадают в снапшот - снапшот хранит старые версии блоков, которые существовали на момент создания снимка.

#### 10. Почему зеркало (raid1) не заменяет резервное копирование?
Зеркало спасает только от выхода из строя диска - если один диск сломался, данные есть на втором. Но если случайно удалить важный файл, изменить его не так, подхватить вирус-шифровальщик или сама ФС логически повредится, то эти изменения сразу запишутся на оба диска зеркала. Бэкап нужен именно для отката к прошлому состоянию или восстановления после случайных действий человека и сбоев программ.

#### 11. Как ваш скрипт определяет, что в системе нет LVM? Как он поведёт себя без прав root?
Скрипт проверяет наличие утилит `pvs`, `vgs` и `lvs` и смотрит, не пустой ли их вывод. Если утилит нет или физических/групповых/логических томов не найдено, скрипт записывает в раздел LVM строку 'LVM не используется' и продолжает работу без ошибки.
<img width="742" height="179" alt="image_2026-12-09_00-05-24" src="https://github.com/user-attachments/assets/ed6d5c77-cc09-40f2-9752-3bda4d5e40d4" />

Без прав root срабатывает функция `check_privileges`: скрипт выводит сообщение о недостатке прав в поток ошибок и завершается, не формируя отчёт, а `trap cleanup EXIT` следит, чтобы не оставалось временных `.tmp-файлов`.
<img width="771" height="154" alt="image_2026-12-09_00-03-48" src="https://github.com/user-attachments/assets/23d912d2-6df4-4603-9c51-7f358b0fce0f" />


#### 12. Для желающих: чем LVM отличается от программного RAID mdadm? В каких случаях вы выберете каждый из них?
mdadm - это инструмент для программного RAID (зеркалирование) из дисков или разделов для отказоустойчивости и скорости. LVM - это менеджер логических томов: он объединяет диски/массивы в гибкие пулы и позволяет легко нарезать тома нужного размера, менять их размер «на лету» и делать снапшоты. 

выбирать: 
 * mdadm - когда нужно собрать классический программный RAID-массив (например, зеркало или массив с чётностью) из нескольких дисков.
 * LVM - когда важно гибко делить место на тома, легко менять их размер и делать снапшоты.

