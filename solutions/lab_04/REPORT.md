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


### **Часть 2. Получение информации и изменение параметров файловой системы**

### **Часть 3.

3.3
<img width="720" height="822" alt="image" src="https://github.com/user-attachments/assets/2d797a70-6e63-4287-9246-572efc21110a" />

###

4.1
<img width="1120" height="526" alt="image" src="https://github.com/user-attachments/assets/d16183e2-4197-4d36-b47f-8a61b2d1ba04" />


4.4
<img width="1017" height="307" alt="image" src="https://github.com/user-attachments/assets/f2f96a3d-5dc5-417a-8ddb-c82c2bcf9822" />

physical extent:  PE Size               4.00 MiB

<img width="1001" height="353" alt="image" src="https://github.com/user-attachments/assets/e2eeb189-da5f-4c3b-b384-74e535e77bbe" />

4.5
<img width="1331" height="486" alt="image" src="https://github.com/user-attachments/assets/a99b42f6-b1b8-4807-9643-2268b4ab185f" />

4.6
<img width="1362" height="751" alt="image" src="https://github.com/user-attachments/assets/6dc15a84-e4e1-47d3-b488-3e13949e9296" />


4.7

4.8
<img width="1404" height="447" alt="image" src="https://github.com/user-attachments/assets/e44f235b-6855-487a-b16b-74bd19f9b25b" />

  <img width="1317" height="334" alt="image" src="https://github.com/user-attachments/assets/759e6ae1-24a6-4344-905e-5392cc9fe122" />


размер тома увеличился на 1Гб

4.9
<img width="737" height="117" alt="image" src="https://github.com/user-attachments/assets/81e7ca66-9f73-445c-b41b-a9cce2f3a799" />

### 5

5.1
<img width="922" height="459" alt="image" src="https://github.com/user-attachments/assets/d9a4f88d-67bd-43f4-835a-e8e0c5011458" />


5.2

5.3
двойной вывод из-за проверки монтирования томов

6

А
6.A.3
убрали диск6 добавили диск6
<img width="1122" height="624" alt="image" src="https://github.com/user-attachments/assets/5a2fcce6-4f53-44e1-bd24-a1fb0d3e3040" />

6.A.7
<img width="843" height="508" alt="image" src="https://github.com/user-attachments/assets/c6eed39b-b58c-4f94-8b3d-b1370cc484be" />

6.А.8
<img width="1400" height="732" alt="image" src="https://github.com/user-attachments/assets/ab86081e-893a-4cd0-a61e-3035d128c040" />

6.A.9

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


Б


