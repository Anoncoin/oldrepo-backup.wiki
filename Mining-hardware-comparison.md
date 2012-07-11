Below are some statistics about the mining performance of various hardware used in a mining rig.

The table shows (mostly) stock clock numbers. 10-20% performance improvement can be achieved with CPU overclocking tools.

'''Notes:'''
* kHash/s = total hashing speed of all cores added together

==Intel CPUs==
{| class="wikitable sortable"
|-
! Model !! kHash/s !! Watts !! Clock (GHz) !! Cores !! Miner !! Command line arguments !! Operating system !! Notes
|-
| Intel Pentium M || 1.23 || ? || 1.60 || 1 || pooler's cpuminer 2.2 || -- || Gentoo Linux, 32-bit || --
|-
| Intel Atom N270 || 2.57 || 5.5 (TDP) || 1.66 || 1 || pooler's cpuminer 2.2.2 || -- || Ubuntu Linux, 32-bit || --
|-
| Intel Atom N450 || 2.61 || 5.5 (TDP) || 1.66 || 1 || pooler's cpuminer 2.2.2 || -- || Ubuntu Linux, 64-bit || --
|-
| Intel Core 2 Duo T5500 || 7.28 || ? || 1.66 || 2 || pooler's cpuminer 2.2.2 || -- || Gentoo Linux, 64-bit || --
|-
| Intel Core 2 Duo T7250 || 5 || ? || 2.00 || 2 || pooler's cpuminer v? || -- || Ubuntu 8 || running under wine
|-
| Intel Core 2 Duo E7300 || 7 || 92 || 2.70 || 2 || pooler's cpuminer v? || -- || Windows XP Pro. 32-bit || idle priority
|-
| Intel Core 2 Duo T7500 || 6.5 || ? || 2.20 || 2 || pooler's cpuminer 2.2 || -- || Windows Vista 32-bit || --
|-
| Intel Core 2 Quad Q8400 || 21.6 || ? || 2.66 || 4 || pooler's cpuminer v? || -- || Windows 7 x64 || --
|-
| Intel Xeon X5450 || 22 || 120 (TDP) || 3.00 || 4 || pooler's cpuminer v? || -- || Ubuntu Server 10.04.3 LTS x86_64 || nice 19
|-
| 2x Intel Xeon E5504 || 42 || &nbsp; || 2.00 || 2x4 || pooler's cpuminer 2.2.2 || -t16 || Gentoo x64 || &nbsp; 
|-
| Intel Core i5 2400 || 17 || ? || 3.10 || 4 || pooler's cpuminer v? || -- || Windows 7 x64 || normal priority 
|-
| Intel Core i5 2500K || 31 || 103 || 5.00 || 4 || pooler's cpuminer v? || -- || Windows 7 x64 || low priority 
|-
| Intel Core i5 2500T || 28 || 45 (TDP) || 2.40 || 4 || pooler's cpuminer v? || -- || Ubuntu 11.10 || --
|-
| Intel Core i7 740QM || 16 || ? || 1.73 || 4 (8 HT) || pooler's cpuminer 2.2 || -- || Windows 7 x64 || --
|-
| Intel Core i7 860 || 25 || 153 || 2.80 || 4 (8 HT) || pooler's cpuminer v? || -- || Gentoo Linux, 64-bit || CFLAGS="-O3 -msse2"
|-
| Intel Core i7 920 || 37 || ? || 2.67 || 4 (8 HT) || pooler's cpuminer 2.2 || -- || Windows 7 x64 || --
|-
| Intel Core i7 2600 || 47.15 || ? || 3.40 || 4 (8 HT) || pooler's cpuminer 2.2 || -- || Ubuntu 11.10 || --
|-
| Intel Core i7 2600K || 49 || ? || 4.60 || 4 (8 HT) || pooler's cpuminer v? || -- || Windows 7 x64 || normal priority 
|-
| Intel Core i7 2630QM || 16 || 50 || 2.00 || 4 (8 HT) || pooler's cpuminer v? || -t 6 || Windows 7 x64 || --
|-
| Intel Core i7 2760QM || 38 || ? || 2.40 || 4 (8 HT) || pooler's cpuminer v? || -- || Ubuntu 11.10, 64-bit || CFLAGS="-m64 -O3"
|-
| Intel Xeon E3-1230 || 44.4 || 80 (TDP) || 3.20 || 4 (8 HT) || pooler's cpuminer 2.2.2 || -- || Debian 6 || --
|}

==AMD CPUs==
The speed in kHash/s of a single core of a K10-based CPU can roughly be calculated multiplying the clock frequency in GHz by 1.85.
{| class="wikitable sortable"
|-
! Model !! kHash/s !! Watts !! Clock (GHz) !! Cores !! Miner !! Command line arguments !! Operating system !! Notes
|-
| AMD Fusion E-350 || 2.4 || 18 (TDP) || 1.60 || 2 || pooler's cpuminer 2.2.2 || -- || Debian 6 || --
|-
| AMD Athlon 64 X2 5600+ || 6.07 || 89 (TDP) || 2.80 || 2 || pooler's cpuminer 2.2.2 || -- || Gentoo Linux, 64-bit || --
|-
| AMD Sempron 145 || 10.65 || 45 (TDP) || 2.80 || 2 || pooler's cpuminer 2.2.2 || -- || Gentoo Linux, 64-bit || --
|-
| AMD Phenom II X4 940 Black Edition || 20 || 125 (TDP) || 3.00 || 4 || pooler's cpuminer v? || -- || Debian 6, 2.6.32-5-amd64 || nice 19
|-
| AMD Phenom II X4 955 Black Edition || 22 || 125 (TDP) || 3.20 || 4 || pooler's cpuminer 2.1.5 || -- || Windows 7 x64 || --
|-
| AMD Phenom II X4 955 Black Edition || 27.85 || 125 (TDP) || 3.90 || 4 || pooler's cpuminer 2.1.5 || -- || Windows 7 x64 || --
|-
| AMD Phenom II X4 965 Black Edition || ~25 || 125 (TDP) || 4.00 || 4 || pooler's cpuminer 2.1.2 || -- || Windows 
7 x64 || low priority
|-
| AMD Phenom II X6 1055T || 34.6 || 125 (TDP) || 3.10 || 6 || pooler's cpuminer v? || -- || Windows 7 x64 || 15% overclock
|-
| AMD Phenom II X6 1055T || 40.1 || 95 (TDP) || 3.50 || 6 || pooler's cpuminer 2.2.2 || -- || Gentoo Linux || 25% overclock
|-
| AMD FX 8120  || 46 || ? || 3.25 || 8 || pooler's cpuminer 2.2.2 || -- || Windows 7 x64 || --
|-
| AMD FX 8120  || 65 || 125 (TDP) || 4.50 || 4M/8T || ufasoft 64-bit miner || -- || Windows 7 x64 || modifed with XOP instructions
|-
| AMD FX 8150  || 56 || 125 (TDP) || 3.60 || 4M/8T || pooler's cpuminer 2.2.2 || -- || Ubuntu 11.10 || --
|-

|}

==Nvidia GPUs==
{| class="wikitable sortable"
|-
! Model !! kHash/s !! PSU Watts !! Clock !! Mem Clock !! Miner !! Notes
|-
| GTX285 || 43 || ? || 680 || 1250 || Reaper v13 Beta || aggression 14
|-
| GTX460 || 55 || ? || ? || ? || Reaper v13 Beta || --
|-
| GTX460M || 30 || ? || 675 || 1250 || Reaper v13 Beta || aggression 15
|-
| GTX560Ti || 71 || ? || ? || ? || Reaper v13 Beta || aggression 12
|-
| GTX560Ti || 84 || ? || 1950 || 2150 || Reaper v13 Beta || aggression 17--stable for a few hours
|-
| GTX570 || 120 || ? || ? || ? || Reaper v13 Beta || --
|-
|}

==ATI (AMD) GPUs==
{| class="wikitable sortable"
|-
! Model !! kHash/s !! PSU Watts !! Clock !! Mem Clock !! Miner !! Notes
|-
| 5830 || 290 || ? || 875 MHz || 1200 MHz || Reaper v13 Beta || Worksize 64, Aggression 18
|-
| 5850 || 409 || 750 || 1000 MHz || 1200 MHz || Reaper v13 Beta 4 x64 || 256 Worksize, Aggression 17, gpu_thread_concurrency 5600, Win7 x64, pekv2
|-
| 5850 || 368 || 750 || 915 MHz || 1200 MHz || Reaper v13 Beta 4 x64 || 256 Worksize, Aggression 17, gpu_thread_concurrency 5600, Win7 x64, pekv2
|-
| 5870 || 226 || 300W || 850 MHz || 1200 MHz || Reaper v13 Beta || --
|-
| 5870 || 310 || 300W || 920 MHz || 1250 MHz || Reaper v13 Beta || XFX board, 5 GPU Threads @ Aggression 18
|-
| 5870 || 440 || 300W || 970 MHz || 1200 MHz || Reaper v13 Beta || Refference card, 5 GPU Threads @ Aggression 18
|-
| 5970 || 750 || ? || 900 MHz || 1100 MHz || Reaper v13 Beta || 5 GPU Threads @ Aggression 17
|-
| 6770 || 210 || 600W || 950 MHz || 1300 MHz || Reaper v13 Beta || @ 256 Worksize @ Aggression 16 @ gpu_thread_concurrency 3100
|-
| 6770 || 143 || &nbsp; || 800 MHz || 1100 MHz || Reaper v13 Beta 4 || @ 256 Worksize @ Aggression 11 @ gap 2  @ gpu_thread_concurrency 3096 // MSI Default Clock
|-
| 6850 || 259 || ? || 925 MHz || 1025 MHz || Reaper v13 Beta || 2 GPU Threads @ 256 Worksize @ Aggression 17
|-
| 6850 || 271 || ? || 945 MHz || 1005 MHz || Reaper v13 Beta || 2 GPU Threads @ 128 Worksize @ Aggression 17
|-
| 6950 || 398 || ? || 800 MHz || 1350 MHz || Reaper v13 Beta || Stock Shaders @ Aggression 18, gpu_thread_concurrency 5632
|-
| 6950 || 522 || 650W || 955 MHz || 1270 MHz || Reaper v13 Beta 4 || Shaders Unlocked (not 6970 bios) @ 256 Worksize, Aggression 19, gpu_thread_concurrency 8192
|-
| 6950 || 445 || 650W || 890 MHz || 1300 MHz || Reaper v13 Beta 4 || Stock Shaders @ 256 Worksize, Aggression 19, gpu_thread_concurrency 8192
|}

==Other==
{| class="wikitable sortable"
|-
! Model !! kHash/s !! Watts !! Clock (MHz) !! Cores !! Miner !! Command line arguments !! Operating system !! Notes
|-
| PowerMac G5 DP 2.3 || 8.5 || 285 || 2300 || 2 || ssvb's cpuminer || -- || Gentoo Linux, 64-bit || CFLAGS="-O3 -mcpu=970 -fstrict-aliasing"
|-
| PlayStation3 FAT 80GB (FW 3.15) || 34 || 129 || 3200 || 1 (2 Hyper) + 6 SPU || ssvb's cpuminer || -- || Gentoo Linux, 32-bit || SPU code compiled with spu-elf-gcc 4.6.2
|-
| ARM 1176JZ(F)-S || 0.18 || ? || 412 || 1 || pooler's cpuminer 2.2.2 || -- || Darwin 10 || iPhone 3G
|-
| ARM Cortex-A8 || 0.56 || ? || 800 || 1 || pooler's cpuminer 2.2.2 || -- || Ubuntu 10.10 ||
|-
| ARM Cortex-A9 || 1.64 || ? || 1200 || 2 || pooler's cpuminer 2.2.2 || -- || Debian 7 armhf || Samsung Galaxy S II
|-
| Fujitsu SPARC64-VII || 8.96 || ? || 2400 || 4 (8 SMT) || pooler's cpuminer 2.1.4 || -- || Solaris 10 || CFLAGS="-m64 -mcpu=v9 -xO5"
|-
| Oracle UltraSPARC T2 || 2.48 || 123 || 1415 || 8 (64 SMT)  || pooler's cpuminer 2.1.4 || -- || Solaris 10 || CFLAGS="-m64 -mcpu=v9 -xO5"
|-
| IBM Power 7 || 2.05 || ? || 3100 || 8 || pooler's cpuminer 2.2.0 || -- || AIX 6.1 || CFLAGS="-maix64 -O3"; 2.05 kHash/s measured with 1 CPU core
|-
|}