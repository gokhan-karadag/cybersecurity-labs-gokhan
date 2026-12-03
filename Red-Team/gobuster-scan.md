## Web directory enumeration with Gobuster

### Command

```bash
gobuster dir -u http://192.168.131.193 -w /usr/share/wordlists/dirb/common.txt
```

### Terminal output

```text
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://192.168.131.193
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
.cvs                 (Status: 403) [Size: 287]
.bash_history        (Status: 403) [Size: 296]
.git/HEAD            (Status: 403) [Size: 292]
.history             (Status: 403) [Size: 291]
.bashrc              (Status: 403) [Size: 290]
.forward             (Status: 403) [Size: 291]
.hta                 (Status: 403) [Size: 287]
.cvsignore           (Status: 403) [Size: 293]
.config              (Status: 403) [Size: 290]
.passwd              (Status: 403) [Size: 290]
.perf                (Status: 403) [Size: 288]
.listings            (Status: 403) [Size: 292]
.listing             (Status: 403) [Size: 291]
.profile             (Status: 403) [Size: 291]
.mysql_history       (Status: 403) [Size: 297]
.rhosts              (Status: 403) [Size: 290]
.htpasswd            (Status: 403) [Size: 292]
.subversion          (Status: 403) [Size: 294]
.ssh                 (Status: 403) [Size: 287]
.svn/entries         (Status: 403) [Size: 295]
.svn                 (Status: 403) [Size: 287]
.swf                 (Status: 403) [Size: 287]
.sh_history          (Status: 403) [Size: 294]
.web                 (Status: 403) [Size: 287]
.cache               (Status: 403) [Size: 289]
.htaccess            (Status: 403) [Size: 292]
0                    (Status: 200) [Size: 7648]
admin                (Status: 403) [Size: 7740]
Admin                (Status: 403) [Size: 7581]
ADMIN                (Status: 403) [Size: 7581]
batch                (Status: 403) [Size: 7875]
cgi-bin/             (Status: 403) [Size: 291]
Entries              (Status: 403) [Size: 290]
includes             (Status: 301) [Size: 321] [--> http://192.168.131.193/includes/]
index.php            (Status: 200) [Size: 7648]
install.mysql        (Status: 403) [Size: 296]
install.pgsql        (Status: 403) [Size: 296]
LICENSE              (Status: 200) [Size: 18092]
misc                 (Status: 301) [Size: 317] [--> http://192.168.131.193/misc/]
modules              (Status: 301) [Size: 320] [--> http://192.168.131.193/modules/]
node                 (Status: 200) [Size: 7648]
profiles             (Status: 301) [Size: 321] [--> http://192.168.131.193/profiles/]
README               (Status: 200) [Size: 5376]
robots               (Status: 200) [Size: 1561]
robots.txt           (Status: 200) [Size: 1561]
Root                 (Status: 403) [Size: 287]
scripts              (Status: 301) [Size: 320] [--> http://192.168.131.193/scripts/]
Search               (Status: 403) [Size: 7584]
search               (Status: 403) [Size: 7584]
server-status        (Status: 403) [Size: 296]
sites                (Status: 301) [Size: 318] [--> http://192.168.131.193/sites/]
themes               (Status: 301) [Size: 319] [--> http://192.168.131.193/themes/]
user                 (Status: 200) [Size: 7501]
web.config           (Status: 200) [Size: 2178]
xmlrpc.php           (Status: 200) [Size: 42]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================
```
