root@ip-10-0-0-1:~# man nc | grep EOF
-bash: child setpgid (41 to 214): Operation not permitted
       -N      shutdown(2) the network socket after EOF on the input.  Some servers require this to finish their work.
               after  EOF on stdin, wait the specified number of seconds and then quit. If seconds is negative, wait forever (default).  Specify‐
       as a ‘client’.  The connection may be terminated using an EOF (‘^D’), as the -N flag was given.
             $ nc [-C] localhost 25 << EOF
             EOF
root@ip-10-0-0-1:~# nc -N 10.0.0.2 31337
pwn.college{My6xF4MWHctQ4OmKXo9y1ZyIef9.0lNyAjNxwyMwkDM2EzW}


הדרך לסגור את פעילות הרשת עם NC זה על ידי ctrl d כאשר שמנו בהפעלה של nc -N הרעיון הוא לסגור את החיבור ולהצהיר על סוף הקלט לא על ידי הריגת NC לפעמים צריך את זה גם כדיי להודיע לצד השני שסיימנו את הקלט ולא סתם לסגור בפתאומיות.

hacker@intercepting-communication~listen:~$ man nc | grep listen
       nc — arbitrary TCP and UDP connections and listens
       nections, send UDP packets, listen on arbitrary TCP and UDP ports, do port scanning, and deal with both IPv4 and IPv6.  Unlike  telnet(1),
       -k      When a connection is completed, listen for another one.  Requires -l.  When used together with the -u option, the server socket is
       -l      Listen for an incoming connection rather than initiating a connection to a remote host.  The destination and port to listen on can
               i.e. nc will listen forever for a connection, with or without the -w flag.  The default is no timeout.
       -z      Only scan for listening daemons, without sending any data to them.  Cannot be used together with -l.
       the socket path to connect to (or listen on if the -l option is given).
       It  is  quite simple to build a very basic client/server model using nc.  On one console, start nc listening on a specific port for a con‐
       nc is now listening on port 1234 for a connection.  On a second console (or a second machine), connect to the machine and port being  lis‐
       By doing this, you create a fifo at /tmp/f and make nc listen at port 1234 of address 127.0.0.1 on ‘server’ side, when a  ‘client’  estab‐
       When  connection is terminated, nc quits as well. Use -k if you want it keep listening, but if the command quits this option won't restart
       Start by using nc to listen on a specific port, with output captured into a file:
       Using a second machine, connect to the listening nc process, feeding it the file which is to be transferred:
       Create and listen on a Unix-domain stream socket:
hacker@intercepting-communication~listen:~$ /challenge/run
root@ip-10-0-0-1:~# nc -l 10.0.0.2 31337
nc: Cannot assign requested address
root@ip-10-0-0-1:~# nc -l 10.0.0.1 31337
pwn.college{kHDtgfY_xXHOSnBykohz2VJrM8O.QXwYzMzwyMwkDM2EzW}
root@ip-10-0-0-1:~# 
