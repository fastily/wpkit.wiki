[Bot](https://en.wikipedia.org/wiki/User:FastilyBot) crontab for Raspberry Pi

```bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/games:/usr/games

# Daily
00 1 * * * cd /home/pi/scripts/;java -jar FindBrokenSPI.jar > task3.txt 2>&1
00 3 * * * cd /home/pi/scripts/;java -jar DDNotifier.jar > task6.txt 2>&1
00 5 * * * cd /home/pi/scripts/;java -jar FindCommonsFFD.jar > task7.txt 2>&1
00 7 * * * cd /home/pi/scripts/;java -jar DateNowCommons.jar > task10.txt 2>&1

# Bi-Weekly
00 2 * * 0,3,5 cd /home/pi/scripts/;java -jar ManageMTC.jar > task1.txt 2>&1
00 4 * * 0,3,5 cd /home/pi/scripts/;java -Xmx256M -jar RemoveBadMTC.jar > task2.txt 2>&1
00 6 * * 0,3,5 cd /home/pi/scripts/;java -jar FindDelComFFD.jar > task8.txt 2>&1

# Weekly
30 11 * * 1 cd /home/pi/scripts/;java -jar UnflagOI.jar > task4.txt 2>&1
30 13 * * 1 cd /home/pi/scripts/;java -Xmx512M -jar FindLicConflict.jar > task5.txt 2>&1
30 15 * * 1 cd /home/pi/scripts/;java -jar FindKeptComFFD.jar > task9.txt 2>&1

# DB Reports
45 6,18 * * * cd /home/pi/scripts/;java -jar FindUntaggedDD.jar > untaggedDD.txt 2>&1
45 23 * * * cd /home/pi/scripts/;java -jar FindOrphanedXfD.jar > orphanedXfD.txt 2>&1
45 22 * * 4 cd /home/pi/scripts/;java -jar TallyLics.jar > tallyLics.txt 2>&1
```