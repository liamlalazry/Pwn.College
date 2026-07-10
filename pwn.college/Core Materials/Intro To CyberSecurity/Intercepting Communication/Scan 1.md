pwn.college{wLA7-VKY_Rg5PlWIQOjuX9t7vys.QXxYzMzwyMwkDM2EzW}
root@ip-10-0-0-1:~# nc 10.0.0.0 31337
root@ip-10-0-0-1:~# for file in "$HOME"/*; do
    echo "$(basename "$file")"
done
-bash: child setpgid (10 to 177): Operation not permitted
-bash: child setpgid (11 to 177): Operation not permitted
Desktop
-bash: child setpgid (12 to 177): Operation not permitted
-bash: child setpgid (13 to 177): Operation not permitted
Downloads
-bash: child setpgid (14 to 177): Operation not permitted
-bash: child setpgid (15 to 177): Operation not permitted
a
-bash: child setpgid (16 to 177): Operation not permitted
-bash: child setpgid (17 to 177): Operation not permitted
college
-bash: child setpgid (18 to 177): Operation not permitted
-bash: child setpgid (19 to 177): Operation not permitted
flag
-bash: child setpgid (20 to 177): Operation not permitted
-bash: child setpgid (21 to 177): Operation not permitted
leap
-bash: child setpgid (22 to 177): Operation not permitted
-bash: child setpgid (23 to 177): Operation not permitted
not-the-flag
root@ip-10-0-0-1:~# for i in {0..255};do ping -c 1 10.0.0.$1 done 
> ^C
root@ip-10-0-0-1:~# for i in {0..255};do ping -c 1 10.0.0.$i done 
> ^C
root@ip-10-0-0-1:~# for i in {0..255};do ping -c 1 10.0.0.$i done 
> ^C
root@ip-10-0-0-1:~# 
root@ip-10-0-0-1:~# for i in {0..255};do ping -c 1 10.0.0.$i done 
> ^C
root@ip-10-0-0-1:~# for i in {0..255};do ping -c 1 10.0.0.$i
> done
PING 10.0.0.0 (10.0.0.0) 56(84) bytes of data.
From 10.0.0.1 icmp_seq=1 Destination Host Unreachable

--- 10.0.0.0 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

PING 10.0.0.1 (10.0.0.1) 56(84) bytes of data.
64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=0.040 ms

--- 10.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.040/0.040/0.040/0.000 ms
PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
From 10.0.0.1 icmp_seq=1 Destination Host Unreachable
