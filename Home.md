https://github.com/aragozin/jvm-tools

java  -jar  sjk-plus-0.8.jar   ttop -s 127.0.0.1:7199  -o CPU   -n 30     
Monitoring threads ...

2017-11-06T15:51:20.923+0800 Process summary 
  process cpu=0.98%
  application cpu=1.31% (user=0.78% sys=0.53%)
  other: cpu=-0.33% 
  thread count: 103
  heap allocation rate 1111kb/s
[022226] user= 0.59% sys= 0.26% alloc= 1020kb/s - RMI TCP Connection(6943)-192.168.37.2
[000162] user= 0.20% sys= 0.03% alloc=  3175b/s - ScheduledFastTasks:1
[000185] user= 0.00% sys= 0.06% alloc=   15kb/s - Thread-10
[000021] user= 0.00% sys= 0.03% alloc=   975b/s - ScheduledTasks:1
[022231] user= 0.00% sys= 0.03% alloc=  3945b/s - JMX server connection timeout 22231
[000109] user= 0.00% sys= 0.02% alloc=  9640b/s - GossipStage:1
[000023] user= 0.00% sys= 0.02% alloc=  2004b/s - Background_Reporter:1
[000160] user= 0.00% sys= 0.01% alloc=  2517b/s - MessagingService-Incoming-/192.168.37.3
[000156] user= 0.00% sys= 0.01% alloc=   441b/s - MessagingService-Outgoing-/192.168.37.3
[000007] user= 0.00% sys= 0.01% alloc=   129b/s - qtp519569038-7 Selector0
[000171] user= 0.00% sys= 0.01% alloc=  2466b/s - GossipTasks:1
[018410] user= 0.00% sys= 0.01% alloc=  1617b/s - MessagingService-Incoming-/192.168.37.4
[000159] user= 0.00% sys= 0.01% alloc=   361b/s - MessagingService-Outgoing-/192.168.37.4
[000037] user= 0.00% sys= 0.00% alloc=   46kb/s - OptionalTasks:1
[000172] user= 0.00% sys= 0.00% alloc=  2381b/s - BatchlogTasks:1
[000187] user= 0.00% sys= 0.00% alloc=   236b/s - HintsWriteExecutor:1
[000022] user= 0.00% sys= 0.00% alloc=    86b/s - EXPIRING-MAP-REAPER:1
[000179] user= 0.00% sys= 0.00% alloc=     0b/s - epollEventLoopGroup-2-4
[000180] user= 0.00% sys= 0.00% alloc=     0b/s - epollEventLoopGroup-2-5
[017404] user= 0.00% sys= 0.00% alloc=     0b/s - threadDeathWatcher-3-1
[000178] user= 0.00% sys= 0.00% alloc=     0b/s - epollEventLoopGroup-2-3
[000014] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-14
[000012] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-12
[000008] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-8
[000011] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-11
[000176] user= 0.00% sys= 0.00% alloc=     0b/s - epollEventLoopGroup-2-1
[000177] user= 0.00% sys= 0.00% alloc=     0b/s - epollEventLoopGroup-2-2
[000013] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-13
[000009] user= 0.00% sys= 0.00% alloc=     6b/s - qtp519569038-9
[000002] user= 0.00% sys= 0.00% alloc=     0b/s - Reference Handler


The real killer feature is the heap allocation rates, which are directly correlatable to GC work. Try setting -o ALLOC instead of CPU to see which threads are putting pressure on GC.