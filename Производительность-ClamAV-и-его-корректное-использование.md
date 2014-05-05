Всем пользователям ClamAV НАСТОЯТЕЛЬНО рекомендую подключать базы Maldet к нему, так как это увеличивает его возможности по обнаружению заразы в разы: [ссылка](https://github.com/pavel-odintsov/Antidoto/wiki/%D0%AD%D1%84%D1%84%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D0%B5-%D0%BE%D0%B1%D0%BD%D0%B0%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-Malware-%D1%81%D0%B8%D0%BB%D0%B0%D0%BC%D0%B8-ClamAv-%D0%B8-Maldet---%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%B7-Maldet-%D0%BA-ClamAV)

### Запуск в многопоточном режиме через демона ClamD
````bash
clamdscan --multiscan --fdpass /usr
```

Результаты:
```bash
/usr/share/myspell/pbot_put_by_odintsov_for_testing_maldet.txt: PHP.Bot FOUND
WARNING: /usr/local/maldetect.bk212490/hexfifo: Not supported file type
WARNING: /usr/local/maldetect/hexfifo: Not supported file type
/usr/lib64/libgcj_bc.so.1.0.0: Heuristics.Broken.Executable FOUND
/usr/lib64/golang/src/pkg/debug/elf/testdata/hello-world-core.gz: Heuristics.Broken.Executable FOUND


----------- SCAN SUMMARY -----------
Infected files: 3
Total errors: 2
Time: 34.176 sec (0 m 34 s)
```
### Запуск в однопоточном режиме через демона Clamd
```bash
clamdscan  --fdpass /usr
```

```bash
/usr/share/myspell/pbot_put_by_odintsov_for_testing_maldet.txt: PHP.Bot FOUND
WARNING: /usr/local/maldetect.bk212490/hexfifo: Not supported file type
WARNING: /usr/local/maldetect/hexfifo: Not supported file type
/usr/lib64/libgcj_bc.so.1.0.0: Heuristics.Broken.Executable FOUND
/usr/lib64/golang/src/pkg/debug/elf/testdata/hello-world-core.gz: Heuristics.Broken.Executable FOUND

----------- SCAN SUMMARY -----------
Infected files: 3
Total errors: 2
Time: 191.848 sec (3 m 11 s)
```

### Запуск через clamscan без демона ClamD

```bash
clamscan -r -i /usr
```

```bash
/usr/share/myspell/pbot_put_by_odintsov_for_testing_maldet.txt: PHP.Bot FOUND

----------- SCAN SUMMARY -----------
Known viruses: 3348835
Engine version: 0.98.1
Scanned directories: 21372
Scanned files: 110721
Infected files: 1
Data scanned: 3229.88 MB
Data read: 3019.08 MB (ratio 1.07:1)
Time: 215.018 sec (3 m 35 s)
```

Итоги:
```bash
Параллельное сканирование через демона ClamAV: 34.176 sec
Однопоточное сканирование через демона ClamAV: 191.848 sec
Сканирование через ClamScan: 215.018 sec
```

Тестовое окружение:

Объем данных:
`du -sh /usr`
`3,4G	/usr`

Число файлов:
`find /usr|wc -l`
`152938`

Версии:
`rpm -qa|grep clam`
`clamav-db-0.98.1-1.el6.x86_64`
`clamav-0.98.1-1.el6.x86_64`
`clamd-0.98.1-1.el6.x86_64`

Подготовка окружения:
```bash
yum install -y clamav clamd
freshclam
/etc/init.c/clamd start
chkconfig clamd on
```

Установка на Debian:
```bash
apt-get update
apt-get install clamav clamav-daemon
freshclam
/etc/init.d/clamav-daemon start
```

