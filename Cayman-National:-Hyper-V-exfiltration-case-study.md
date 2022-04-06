## Cayman National

Established in the Isle of Man, since 1985 [Cayman National](https://www.camanabay.com/things-to-do-grand-cayman/cayman-national/) offers a range of local private client wealth management services encompassing Banking, Fiduciary and Fund Custody Services. It forms part of the Cayman National Corporation group of companies, with offices located in the Isle of Man, Cayman Islands and Dubai.

Cayman National Corporation was set up in 1974 and has provided its customers with a comprehensive range of domestic and international financial services. Its portfolio of clients range from wealthy individuals and their families through to entrepreneurs, smaller companies, investment business, financial intermediaries and charitable concerns.

## 2019 leak

In 2019, popular hacktivist Phineas Fisher [released](https://securityaffairs.co/wordpress/94136/data-breach/cayman-national-bank-data-leak.html) about 2 terabytes of data stolen from Cayman National. That leak included, amongst other files, "October 2019" directory with 11 7-Zip archives, containing 25 virtual drive image files in [Hyper-V format](https://github.com/drivebadger/drivebadger/wiki/Exfiltrating-virtual-servers) (VHD and VHDX).

Analysis within this case study is based on this leak.

## First look at the files


|                                                | image size \[MB\] | number of partitions | total space usage \[MB\] | total space usage \[%\] | total files   |
| ---------------------------------------------- | ----------------- | -------------------- | ------------------------ | ----------------------- | ------------- |
|                                                |                   |                      |                          |                         |               |
|                                                |                   |                      |                          |                         |               |
| Athol/Virtual Hard Disks/Athol\_C.vhd          | 71 680            | 2                    | 61522                    | 85,83                   | 301381        |
| Athol/Virtual Hard Disks/Athol\_S.vhd          | 430 080           | 1                    | 345568                   | 80,35                   | 405639        |
| CN-AMLT/CN-AMLT\_C.vhdx                        | 51 204            | 3                    | 24351                    | 47,56                   | 167501        |
| CN-FS01/CN-FS01\_C.vhdx                        | 71 684            | 3                    | 26569                    | 37,06                   | 204568        |
| CN-PAMLT/CN-PAMLT\_C.vhdx                      | 51 204            | 3                    | 26015                    | 50,81                   | 169695        |
| CN-ProBank/CN-ProBanx\_C.vhdx                  | 102 404           | 3                    | 98662                    | 96,35                   | 317480        |
| CN-WEB/CN-WEB\_C.vhdx                          | 51 204            | 3                    | 12996                    | 25,38                   | 137013        |
| Hyper-V/Virtual Hard Disks/CaymanUAT\_C.vhd    | 184 320           | 2                    | 118982                   | 64,55                   | 200817        |
| Hyper-V/Virtual Hard Disks/CN-AMLTS\_C.vhdx    | 92 164            | 3                    | 81938                    | 88,9                    | 188364        |
| Hyper-V/Virtual Hard Disks/CN-BPM\_C.vhdx      | 40 964            | 3                    | 38462                    | 93,89                   | 239471        |
| Hyper-V/Virtual Hard Disks/CN-Intranet\_C.vhdx | 40 964            | 3                    | 25609                    | 62,52                   | 224476        |
| Hyper-V/Virtual Hard Disks/CN-LFR\_C.vhdx      | 61 444            | 3                    | 45628                    | 74,26                   | 200967        |
| Hyper-V/Virtual Hard Disks/CN-LFR\_E.vhdx      | 409 604           | 1                    | 291757                   | 71,23                   | 6467670       |
| Hyper-V/Virtual Hard Disks/CN-LFR\_F.vhdx      | 204 804           | 1                    | 90480                    | 44,18                   | 2206860       |
| Hyper-V/Virtual Hard Disks/CN-LFRT\_C.vhdx     | 61 444            | 3                    | 20720                    | 33,72                   | 161189        |
| Hyper-V/Virtual Hard Disks/CN-SQL\_C.vhdx      | 61 444            | 3                    | 20295                    | 33,03                   | 119963        |
| Hyper-V/Virtual Hard Disks/CN-SQL\_E.vhdx      | 153 604           | 1                    | 3108                     | 2,02                    | 1648          |
| Primacy/Primacy\_C.vhd                         | 104 448           | 2                    | 91207                    | 87,32                   | 233394        |
| Primacy/Primacy\_E.vhd                         | 266 240           | 1                    | 90596                    | 34,03                   | 25077         |
| Primacy2016\_SQL/SQL\_C.vhdx                   | 102 404           | 2                    | 93453                    | 91,26                   | 369913        |
| Primacy2016\_SQL/SQL\_D.vhdx                   | 307 204           | 1                    | 230271                   | 74,96                   | 18520         |
|                                                |                   |                      |                          |                         |               |
|                                                | 2 920 512         |                      |                          | 60,91                   | 12361606      |
|                                                | (total MB)        |                      |                          | (avg)                   | (total files) |




## Legal disclaimer

1. While the leaked files are very easy to find, we cannot provide direct links to them for obvious legal reasons.

2. We did not process data from these files for any other reason, than testing and benchmarking of Drive Badger exfiltration process itself, and preparing this case study. We are not interested in any details regarding Cayman National business operations. And we were not involved in, or affiliated with the original leak in any way.
