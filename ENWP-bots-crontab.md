[Bot](https://en.wikipedia.org/wiki/User:FastilyBot) crontab for Raspberry Pi

```bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/games:/usr/games

45 20 * * 0,3,5 cd /home/pi/scripts/;java -jar ManageMTC.jar > task1.txt 2>&1
15 5 * * 1,4,6 cd /home/pi/scripts/;java -Xmx256M -jar RemoveBadMTC.jar > task2.txt 2>&1
30 3 * * * cd /home/pi/scripts/;java -jar FindBrokenSPI.jar > task3.txt 2>&1
00 12 * * 2 cd /home/pi/scripts/;java -jar UnflagOI.jar > task4.txt 2>&1
00 14 * * 0 cd /home/pi/scripts/;java -Xmx512M -jar FindLicConflict.jar > task5.txt 2>&1
00 1 * * * cd /home/pi/scripts/;java -jar DDNotifier.jar > task6.txt 2>&1
00 2 * * * cd /home/pi/scripts/;java -jar FindCommonsFFD.jar > task7.txt 2>&1
00 4 * * 2,4,6 cd /home/pi/scripts/;java -jar FindDelComFFD.jar > task8.txt 2>&1
00 10 * * 5 cd /home/pi/scripts/;java -jar FindKeptComFFD.jar > task9.txt 2>&1
00 15 * * * cd /home/pi/scripts/;java -jar DateNowCommons.jar > task10.txt 2>&1

00 6,18 * * * cd /home/pi/scripts/;java -jar FindUntaggedDD.jar > untaggedDD.txt 2>&1
00 8 * * * cd /home/pi/scripts/;java -jar FindOrphanedXfD.jar > orphanedXfD.txt 2>&1
30 8 * * 1 cd /home/pi/scripts/;java -jar TallyLics.jar > tallyLics.txt 2>&1
```