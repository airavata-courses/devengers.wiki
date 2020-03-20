### Using OpenStack Horizon For Creating 4 Instances:
Citing: https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/44826638/Using+the+OpenStack+Horizon+GUI+Interface

Instance 1: DevengersJenkins(Jenkins Master)
Instance 2: (Kubernetes-Master)
Instance 3: (Kubernetes-Worker1)
Instance 4: (Kubernetes-Worker2)

All the 4 instances are created using following steps:

1. Set the Allocation : TG-CCR180043
3. Click on the Project -> Compute -> Instances -> Launch Instance
3. [Details]Select Instance Name -> As per your choice, Description -(Instance Functionality 
    Description), Availability Zone-(Check Any), Count (Check -> 1) -> click on Next
4. [Source] Select Boot Source -> Image -> Select 'JS-API-Featured-Ubuntu18-Feb-14-2020' '8.00 GB' Image. 
   Click on next
5. [Flavor] Select m1.quad for Kubernetes(master and slave node) Else Select m1.medium for Jenkins.
6. [Networks] Select Devengers_net, Click on next
7. [Network Ports] Skip Click on next
8. [Security Groups] Select Devengers_security_group, click on next
9. [Key Pair] Select key as Devengers, Click on Launch Instance
10. Once the Instance is created -> On the extreme right side you will see Actions tab, Under that select 
    dropdown from "Create Snapshot" -> Associate a Floating IP. Select a Floating IP that's available.
    Note the floating IP for every instance as you will need this to ssh the instance. 