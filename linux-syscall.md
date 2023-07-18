<details>
 <summary>linux syscall numbers</summary>

```
0: sys_restart_syscall	/* 0 - old "setup()" system call, used for restarting */
1: sys_exit
2: ptregs_fork
3: sys_read
4: sys_write
5: sys_open		/* 5 */
6: sys_close
7: sys_waitpid
8: sys_creat
9: sys_link
10: sys_unlink	/* 10 */
11: ptregs_execve
12: sys_chdir
13: sys_time
14: sys_mknod
15: sys_chmod		/* 15 */
16: sys_lchown16
17: sys_ni_syscall	/* old break syscall holder */
18: sys_stat
19: sys_lseek
20: sys_getpid	/* 20 */
21: sys_mount
22: sys_oldumount
23: sys_setuid16
24: sys_getuid16
25: sys_stime		/* 25 */
26: sys_ptrace
27: sys_alarm
28: sys_fstat
29: sys_pause
30: sys_utime		/* 30 */
31: sys_ni_syscall	/* old stty syscall holder */
32: sys_ni_syscall	/* old gtty syscall holder */
33: sys_access
34: sys_nice
35: sys_ni_syscall	/* 35 - old ftime syscall holder */
36: sys_sync
37: sys_kill
38: sys_rename
39: sys_mkdir
40: sys_rmdir		/* 40 */
41: sys_dup
42: sys_pipe
43: sys_times
44: sys_ni_syscall	/* old prof syscall holder */
45: sys_brk		/* 45 */
46: sys_setgid16
47: sys_getgid16
48: sys_signal
49: sys_geteuid16
50: sys_getegid16	/* 50 */
51: sys_acct
52: sys_umount	/* recycled never used phys() */
53: sys_ni_syscall	/* old lock syscall holder */
54: sys_ioctl
55: sys_fcntl		/* 55 */
56: sys_ni_syscall	/* old mpx syscall holder */
57: sys_setpgid
58: sys_ni_syscall	/* old ulimit syscall holder */
59: sys_olduname
60: sys_umask		/* 60 */
61: sys_chroot
62: sys_ustat
63: sys_dup2
64: sys_getppid
65: sys_getpgrp	/* 65 */
66: sys_setsid
67: sys_sigaction
68: sys_sgetmask
69: sys_ssetmask
70: sys_setreuid16	/* 70 */
71: sys_setregid16
72: sys_sigsuspend
73: sys_sigpending
74: sys_sethostname
75: sys_setrlimit	/* 75 */
76: sys_old_getrlimit
77: sys_getrusage
78: sys_gettimeofday
79: sys_settimeofday
80: sys_getgroups16	/* 80 */
81: sys_setgroups16
82: sys_old_select
83: sys_symlink
84: sys_lstat
85: sys_readlink	/* 85 */
86: sys_uselib
87: sys_swapon
88: sys_reboot
89: sys_old_readdir
90: sys_old_mmap	/* 90 */
91: sys_munmap
92: sys_truncate
93: sys_ftruncate
94: sys_fchmod
95: sys_fchown16	/* 95 */
96: sys_getpriority
97: sys_setpriority
98: sys_ni_syscall	/* old profil syscall holder */
99: sys_statfs
100: sys_fstatfs	/* 100 */
101: sys_ioperm
102: sys_socketcall
103: sys_syslog
104: sys_setitimer
105: sys_getitimer	/* 105 */
106: sys_newstat
107: sys_newlstat
108: sys_newfstat
109: sys_uname
110: ptregs_iopl	/* 110 */
111: sys_vhangup
112: sys_ni_syscall	/* old "idle" system call */
113: ptregs_vm86old
114: sys_wait4
115: sys_swapoff	/* 115 */
116: sys_sysinfo
117: sys_ipc
118: sys_fsync
119: ptregs_sigreturn
120: ptregs_clone	/* 120 */
121: sys_setdomainname
122: sys_newuname
123: sys_modify_ldt
124: sys_adjtimex
125: sys_mprotect	/* 125 */
126: sys_sigprocmask
127: sys_ni_syscall	/* old "create_module" */
128: sys_init_module
129: sys_delete_module
130: sys_ni_syscall	/* 130:	old "get_kernel_syms" */
131: sys_quotactl
132: sys_getpgid
133: sys_fchdir
134: sys_bdflush
135: sys_sysfs		/* 135 */
136: sys_personality
137: sys_ni_syscall	/* reserved for afs_syscall */
138: sys_setfsuid16
139: sys_setfsgid16
140: sys_llseek	/* 140 */
141: sys_getdents
142: sys_select
143: sys_flock
144: sys_msync
145: sys_readv		/* 145 */
146: sys_writev
147: sys_getsid
148: sys_fdatasync
149: sys_sysctl
150: sys_mlock		/* 150 */
151: sys_munlock
152: sys_mlockall
153: sys_munlockall
154: sys_sched_setparam
155: sys_sched_getparam   /* 155 */
156: sys_sched_setscheduler
157: sys_sched_getscheduler
158: sys_sched_yield
159: sys_sched_get_priority_max
160: sys_sched_get_priority_min  /* 160 */
161: sys_sched_rr_get_interval
162: sys_nanosleep
163: sys_mremap
164: sys_setresuid16
165: sys_getresuid16	/* 165 */
166: ptregs_vm86
167: sys_ni_syscall	/* Old sys_query_module */
168: sys_poll
169: sys_nfsservctl
170: sys_setresgid16	/* 170 */
171: sys_getresgid16
172: sys_prctl
173: ptregs_rt_sigreturn
174: sys_rt_sigaction
175: sys_rt_sigprocmask	/* 175 */
176: sys_rt_sigpending
177: sys_rt_sigtimedwait
178: sys_rt_sigqueueinfo
179: sys_rt_sigsuspend
180: sys_pread64	/* 180 */
181: sys_pwrite64
182: sys_chown16
183: sys_getcwd
184: sys_capget
185: sys_capset	/* 185 */
186: ptregs_sigaltstack
187: sys_sendfile
188: sys_ni_syscall	/* reserved for streams1 */
189: sys_ni_syscall	/* reserved for streams2 */
190: ptregs_vfork	/* 190 */
191: sys_getrlimit
192: sys_mmap_pgoff
193: sys_truncate64
194: sys_ftruncate64
195: sys_stat64	/* 195 */
196: sys_lstat64
197: sys_fstat64
198: sys_lchown
199: sys_getuid
200: sys_getgid	/* 200 */
201: sys_geteuid
202: sys_getegid
203: sys_setreuid
204: sys_setregid
205: sys_getgroups	/* 205 */
206: sys_setgroups
207: sys_fchown
208: sys_setresuid
209: sys_getresuid
210: sys_setresgid	/* 210 */
211: sys_getresgid
212: sys_chown
213: sys_setuid
214: sys_setgid
215: sys_setfsuid	/* 215 */
216: sys_setfsgid
217: sys_pivot_root
218: sys_mincore
219: sys_madvise
220: sys_getdents64	/* 220 */
221: sys_fcntl64
222: sys_ni_syscall	/* reserved for TUX */
223: sys_ni_syscall
224: sys_gettid
225: sys_readahead	/* 225 */
226: sys_setxattr
227: sys_lsetxattr
228: sys_fsetxattr
229: sys_getxattr
230: sys_lgetxattr	/* 230 */
231: sys_fgetxattr
232: sys_listxattr
233: sys_llistxattr
234: sys_flistxattr
235: sys_removexattr	/* 235 */
236: sys_lremovexattr
237: sys_fremovexattr
238: sys_tkill
239: sys_sendfile64
240: sys_futex		/* 240 */
241: sys_sched_setaffinity
242: sys_sched_getaffinity
243: sys_set_thread_area
244: sys_get_thread_area
245: sys_io_setup	/* 245 */
246: sys_io_destroy
247: sys_io_getevents
248: sys_io_submit
249: sys_io_cancel
250: sys_fadvise64	/* 250 */
251: sys_ni_syscall
252: sys_exit_group
253: sys_lookup_dcookie
254: sys_epoll_create
255: sys_epoll_ctl	/* 255 */
256: sys_epoll_wait
257: sys_remap_file_pages
258: sys_set_tid_address
259: sys_timer_create
260: sys_timer_settime		/* 260 */
261: sys_timer_gettime
262: sys_timer_getoverrun
263: sys_timer_delete
264: sys_clock_settime
265: sys_clock_gettime		/* 265 */
266: sys_clock_getres
267: sys_clock_nanosleep
268: sys_statfs64
269: sys_fstatfs64
270: sys_tgkill	/* 270 */
271: sys_utimes
272: sys_fadvise64_64
273: sys_ni_syscall	/* sys_vserver */
274: sys_mbind
275: sys_get_mempolicy
276: sys_set_mempolicy
277: sys_mq_open
278: sys_mq_unlink
279: sys_mq_timedsend
280: sys_mq_timedreceive	/* 280 */
281: sys_mq_notify
282: sys_mq_getsetattr
283: sys_kexec_load
284: sys_waitid
285: sys_ni_syscall		/* 285 */ /* available */
286: sys_add_key
287: sys_request_key
288: sys_keyctl
289: sys_ioprio_set
290: sys_ioprio_get		/* 290 */
291: sys_inotify_init
292: sys_inotify_add_watch
293: sys_inotify_rm_watch
294: sys_migrate_pages
295: sys_openat		/* 295 */
296: sys_mkdirat
297: sys_mknodat
298: sys_fchownat
299: sys_futimesat
300: sys_fstatat64		/* 300 */
301: sys_unlinkat
302: sys_renameat
303: sys_linkat
304: sys_symlinkat
305: sys_readlinkat		/* 305 */
306: sys_fchmodat
307: sys_faccessat
308: sys_pselect6
309: sys_ppoll
310: sys_unshare		/* 310 */
311: sys_set_robust_list
312: sys_get_robust_list
313: sys_splice
314: sys_sync_file_range
315: sys_tee			/* 315 */
316: sys_vmsplice
317: sys_move_pages
318: sys_getcpu
319: sys_epoll_pwait
320: sys_utimensat		/* 320 */
321: sys_signalfd
322: sys_timerfd_create
323: sys_eventfd
324: sys_fallocate
325: sys_timerfd_settime	/* 325 */
326: sys_timerfd_gettime
327: sys_signalfd4
328: sys_eventfd2
329: sys_epoll_create1
330: sys_dup3			/* 330 */
331: sys_pipe2
332: sys_inotify_init1
333: sys_preadv
334: sys_pwritev
335: sys_rt_tgsigqueueinfo	/* 335 */
336: sys_perf_event_open
337: sys_recvmmsg
```
</details>

syscall abi

- syscall number: eax
- args: 1=ebx, 2=ecx, 3=edx, 4=esi, 5=edi, 6=ebp
- return: eax
