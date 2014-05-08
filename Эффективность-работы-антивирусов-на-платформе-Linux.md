В течение последних 2-3 недель (с конца апреля до 8го мая 2014) с помощью Antidoto и в процессе его отладки мною было обнаружено большое число зловредного ПО на различных Linux машинах. Оно по-разному пробиралось на серверы, но было обнаружено и удалено с машин с исправлением исходных причин заражения. В процессе этого было изъято большое число исполняемых файлов, которые были тщательным образом проанализированы в запущенном виде и после этого нейтрализованы. Наиболее интересные экземпляры исследованы [здесь](https://github.com/pavel-odintsov/Antidoto/wiki/%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7-%D1%80%D0%B0%D0%B7%D0%BB%D0%B8%D1%87%D0%BD%D0%BE%D0%B3%D0%BE-%D0%B7%D0%BB%D0%BE%D0%B2%D1%80%D0%B5%D0%B4%D0%BD%D0%BE%D0%B3%D0%BE-%D0%9F%D0%9E).После изъятия все файлы были проверены ведущими антивирусами и результаты проверок приведены ниже.

* apache2_rootkit_from_srv_277274 ced2ebfccfe2d52f362908020acd5831 [0/51](https://www.virustotal.com/ru/file/103e9972afdbe01061291137705183ea5c91b3a6ba07c22a9c0a50d2eab97bcc/analysis/)
* apache_rootkit_from_srv_277274 614ad37e6755ef7443addd2df27256c2  [0/51](https://www.virustotal.com/ru/file/97601c86d3d757d2db0d5e115be6f7b65a37fc9b112be32b15c1639ff893eb36/analysis/)
* atd_virus_ovz17 36f6c1169433cc8a78498d54393132ed [1/51](https://www.virustotal.com/ru/file/93320d3a49b11f9180dfe45973fb9f4b70e02021989ec5e80402b70c049b698d/analysis/) только Kaspersky, после репорта
* fake_sshd_mc e3305c8ae035d81d75cf0d4ea2ba1131 [0/52](https://www.virustotal.com/ru/file/b128ae95a8223fb43dce759f16237489fc1a51d59d24ea3b7ce6707f8c610ab6/analysis/1399548817/)
* irc_bouncer_hidden_as_ssh_from_5560 d7cb8d530dd813f34bdcf1b6c485589b [1/52](https://www.virustotal.com/ru/file/fc931afe19846305625b023a37c464a427fc3d632f63e6b79811e8cde4ca67ea/analysis/1399548894/) только Avast, ELF:PsyBNC-A [PUP]	
* jawa 36c97cdd3caccbacb37708e84b22a627 [0/52](https://www.virustotal.com/ru/file/26200cb05c2218fca1e3284a2aaa6dd33281f0811c9eaaa51daf3e64319c4a82/analysis/)
* libworker.so a6765b7ab914e042a6f8e1adb59c08b9 [2/52](https://www.virustotal.com/ru/file/bb383fa9ecd3db9931610f9966555ec77e9528692b4fd7e8400749d936050296/analysis/) Kaspersky Avast
* pine_virus_from_2441 88cc70e9f07654d5afc392bf4e135d87 [0/52](https://www.virustotal.com/ru/file/72b5bbd43b0fbedaa64078f584bfa654244b2f1fc134b15d16b07bf7b0b998a4/analysis/)
* ps_virus_ct_6205 21f9a5ee8af73d2156333a654130f3f8 [1/49](https://www.virustotal.com/ru/file/88df86e0d9a195960c357f7f97c55a4a8aa85c5599e035328812e2a82b3a10b6/analysis/) Kaspersky, после нашего репорта.
* sfewfesfs f9ad37bc11a4f5249b660cacadd14ad3 [3/52](https://www.virustotal.com/ru/file/50e3c0c9f6827aa3b6a8922e7b5d892fe69cb542af4d5c0f745f6ea92afe3f02/analysis/) Avast, Gdata, Qihoo-360	 
* sfewfesfsh 9b6283e656f276c15f14b5f2532d24d2 [5/52](https://www.virustotal.com/ru/file/71ffe17d5fcb1ba957dffa81ca0e2a4b59739d382d33b553cc94464b785cf5ee/analysis/) DrWeb, Kaspersky, Qihoo-360, TrendMicro-HouseCall, ViRobot
* sshd_32_bit_fake_from_2453 0c0dc04b427e8e2bf90fcc4e6dc6cbc9 [0/52](https://www.virustotal.com/ru/file/9f04ecde9d0eb805b11cc1ac33afd7a2b7a96674eceb924fc7b046d4ce434628/analysis/)
* virus_from_43165 a6752df85f35e6adcfa724eb5e15f6d0 [1/52](https://www.virustotal.com/ru/file/71b4dc80275298d11904a082102ed5aee584651370d7c744f20822f9dcb0f79a/analysis/1399549338/) Только Kaspersky, после нашего репорта
* named_bitcoin_virus 99ca61919f5afbdb3c0e07c30fad5bb1 [9/52](https://www.virustotal.com/ru/file/ab5dbecbb235436a92f8d2b1171a3c88b8035032ebfc63fb687a17e6da590296/analysis/) Avast, Bkav, DrWeb, ESET-NOD32, Fortinet, Kaspersky, TrendMicro, TrendMicro-HouseCall, VBA32

Все вирусы были отправлены на Virustotal и могут быть найдены по хэшам (в том числе сотрудниками AV компаний), все вирусы были перданы в компанию ClamAv, часть вирусов была передана в компанию Kaspersky.

### Итого, 14 типов подтвержденно зловредного ПО:
* 6 из них не определяются никаким антивирусным ПО
* 3 определяются антивирусом Касперского только после получения багрепорта от нас
* 1 определяется только антивирусом Avast
* 4 типа зловредного ПО определяются более чем одним антивирусом. 

Победителей я бы распределил так:
* Avast (безоговорочная победа)
* Kaspersky (более-менее, наши посылки не учиытвались в анализе)
* DrWeb (2 вируса, мало, но лучше, чем что-то)

Хочется обратить внимание на то, что все указанное зловредное ПО было обнаружено с помощью пакета Antidoto, которое имеет эвристические алгоритмы обнаружения каждого из них.

Update: в данный момент все вирусы были полностью отправлены в DrWeb и Kaspersky, ClamAV. Остальным отправлять очень лениво. 

### Выводы

А они печальные - даже от базовых очень стандартных вирусов (многие из приведенных мною загружались на VirusTotal еще несколько лет назад и до сих пор никем не определяются) антивирусы не предоставляют НИКАКОЙ ЗАЩИТЫ вообще.

Что же делать? Иметь очень хорошего системного администратора и использовать проверенные диагностические утилиты - netstat, ss, lsof и другие в дополнение к тулкиту Antidoto :)