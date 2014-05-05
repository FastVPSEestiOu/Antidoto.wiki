Тестовое окружение:

1. ### Запуск в многопоточном режиме через демона ClamD:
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
2. Запуск в однопоточном режиме через демона Clamd:

ЫЫЫ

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