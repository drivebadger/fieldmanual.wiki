War is not just about tanks, missiles, rifles and other "classic warfare" equipment, as known from WW2 and previous military conflicts.

**Today**, war is also - if not more - about IT and communication infrastructure. About all these systems, that allow modern society to communicate between each other.


## Basic facts about IT infrastructure in Russia

Russian IT infrastructure is quite different, than in many countries:

- all government and official infrastructure is required to be located in Russia, without relying on external cloud providers
- since 2019, services provided by Amazon Web Services, Microsoft Azure, Google Cloud etc. are completely forbidden for official use
- of course they use virtualization, just like the rest of IT world - but mostly on local, on-premise infrastructure
- mostly on VMware vSphere and Hyper-V - or free VMware ESXi in smaller offices and companies

In March 2022, Russian authorities announced that they want to go even further about their "Internet independence" - which is obviously related to their war against Ukraine:


<img src="https://payload.pl/wp-content/uploads/2022/03/russia-cut1.jpg" width="200">

<img src="https://payload.pl/wp-content/uploads/2022/03/russia-cut2.jpg" width="200">


## What is Drive Badger

Drive Badger is a platform for data exfiltration – which means, for **copying data from someone's computer or mobile device to external USB drive**. Mostly in a stealth way, without knowledge or consent of the owner. Invisible to the installed security software: anti-virus, DLP, SIEM, EDR etc.

But Drive Badger is different than forensic tools. It's not focused on securing and documenting evidence. Instead, it's focused around splitting all found data into:

- valuable data, worth exfiltration
- worthless data, excluded from exfiltration thanks to over 400 unique [exclusion rules](https://github.com/drivebadger/drivebadger/wiki/Exclusion-rules)

Using this approach, Drive Badger is able to reduce the amount of files to be copied by 95% (typically), and also save a lot of time.


## How Drive Badger can help as warfare tool?

Drive Badger can do much more, than just exfiltration. Let's focus on 3 key aspects: support for [virtualization servers](https://github.com/drivebadger/drivebadger/wiki/Exfiltrating-virtual-servers), [filesystem injection](https://github.com/drivebadger/drivebadger/wiki/Filesystem-injection-support) and automated [key matching](Configuring-encryption-keys) for [encrypted drives](https://github.com/drivebadger/drivebadger/wiki/Encryption-support).

### Exfiltrating VMware and Hyper-V servers

The problem with exfiltrating virtualization servers is about **drive space reservation**: they contain several virtual drive image files, where only a small degree of reserved space is occupied by valuable files, while all the rest space:

- is free - just like in any other computer, but multiplied by the number of virtual machines
- is occupied by files and directories that would have been skipped by Drive Badger's [exclusion rules](Exclusion-rules)

Drive Badger can recognize virtual drive image files, mount them just like physical drives, and recursively exfiltrate their contents. This allows quick **exfiltration of big, specialized virtualization servers hosted in data centers**, with hundreds of virtual machines - which are popular in Russia because of their internal restrictions.

### Support for filesystem injections

While Drive Badger's main functionality is data exfiltration, it is also **able to make changes to the copied filesystem**: create files or directories, write data into them, rename, delete etc. We call this feature "filesystem injection" and it is done by "injectors". See [injectors-playground](https://github.com/drivebadger/injectors-playground) repository for example scripts.

During war, it can be used for:

- [injecting files](https://github.com/drivebadger/injectors-playground/blob/master/ntfs/injector.sh) that may constitute evidence or discredit chosen people (after finding them "officially" later) - including to filesystems [encrypted](https://github.com/drivebadger/drivebadger/wiki/Filesystem-injection-support) by Bitlocker, VeraCrypt or LUKS
- [injecting keys allowing remote access](https://github.com/drivebadger/injectors-playground/tree/master/luks) (eg. to `~/.ssh/authorized_keys` for selected users)
- replacing passwords stored in files like `/etc/shadow`, `.htpasswd` or other
- injecting all kinds of malicious software:
   - backdoors allowing for remote access in non-standard ways
   - spyware allowing to receive data from the device in the future
   - ransomware or wipers, that can encrypt, wipe or modify some important data at later stage (long after you finish and get back safely)


### Support for 



## Legal aspects

Remember that [taking part in hostilities may be legal or not](https://github.com/drivebadger/project/wiki/Legal-questions), depending on your legal status (soldier, any kind of "spy", civillian etc.). You are solely responsible for all potential law infringements and/or misfeasances of duties. We **just provide an universal tool**, like eg. knife.

Legal disclaimer: intention of this product, is not an incitement for a crime. Rather, Drive Badger is mainly intended to be used in countries, where using such tools is legal (because of any reason, including war), or at most, can be a subject to possible disciplinary action between the end user and his/her employer.
