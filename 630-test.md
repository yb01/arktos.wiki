**630 components**

    Test clients to simulate schedulers ( only the registration, list, watch part  + cache of the schedulers, 
    each scheduler will list 25K nodes and watch -- fixed dimension for now -- we are not testing scheduler logic for now
         |
         |
    Resource management service ( 630 )
         |
         |
    Test data service to simulate the regional resource managers, each simulate one region with 10 RP clusters       

**630 basic test criteria**
```
   Resource management service sustains with 500K nodes simulated, 10-30 minutes, 
   N node change ( update and add , at ~2 min time, 5k changes, ~5 min mark, 25k changes,  ~7 minutes: 1k changes. 
   -- repeat.

   basic base line cases with 10 minutes duration
   basic test cases with 30 minutes duration

   _(not a must have bar): node changes from simulator to scheduler within 5 seconds._

```
**630 test env setup**

    Single Resource management service instance on one server machine 
    ( start with gce n1-32 VM with 32 core and 120GB Ram, 500GB SSD, premium  network )

    ( client sides and the resource simulator sides can start with ni-16 core VMs)

    N test data service machines with one machine to simulate 1 region, so for 10 region test, there will be 10 machines.
    M test client machines with one machine to simulate 10 scheduler, so for 100 scheduler test, there will be 10 machines.

**630 data config**

Basic cases:

    (baseline2-1) total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs. with 10 scheduler ( with 5K nodes instead of 25k)
    (baseline) total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 1 scheduler.
    (baseline2) total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 10 scheduler.
    total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 20 schedulers

stretched goals:

    field goal: total 1m nodes, in 5 regions, one region with 200K nodes, in 10 RPs, each RP with 20K, with 40 schedulers
    touch down: total 2m nodes, in 10 regions, one region with 200K nodes, in 20 RPs, each RP with 10K, with 200 schedulers

**630 test client Operations**

Each scheduler will do register, list and watch for its nodes for designated time.
todo: add the service APIs here:

**Test automation**

Admin k8s cluter
simulators run as containers, deployed with node labels
