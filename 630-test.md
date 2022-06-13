**630 components **

    Test clients to simulate schedulers ( only the registration, list, watch part  + cache of the schedulers, 
    each scheduler will list 25K nodes and watch -- fixed dimension for now -- we are not testing scheduler logic for now
         |
         |
    Resource management service ( 630 )
         |
         |
    Test data service to simulate the regional resource managers, each simulate one region with 10 RP clusters       

**630 basic test criteria**

   Resource management service sustains with 500K nodes simulated.

**630 test env setup**

    Single Resource management service instance on one server machine 
    ( start with gce n1-64 VM with 64 core and 240GB Ram, 500GB SSD, premium  network )

    N test data service machines with one machine to simulate 1 region, so for 10 region test, there will be 10 machines.
    M test client machines with one machine to simulate 10 scheduler, so for 100 scheduler test, there will be 10 machines.

**630 data config**

Basic cases:

    (baseline) total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 1 scheduler.
    (baseline2) total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 10 scheduler.
    total 500K nodes, in 2 regions, one region with 250K nodes in 10 RPs, with 20 schedulers
    total 500K nodes, in 10 regions, one region with 50K nodes, in 10 RPs, with 20 schedulers

stretched goals:

    (baseline) total 1m nodes, in 5 regions, one region with 200K nodes, in 10 RPs, each RP with 20K, with 1 schedulers
    (baseline2) total 1m nodes, in 5 regions, one region with 200K nodes, in 10 RPs, each RP with 20K, with 10 schedulers
    total 1m nodes, in 5 regions, one region with 200K nodes, in 10 RPs, each RP with 20K, with 40 schedulers
    total 1m nodes, in 10 regions, one region with 100K nodes, in 10 RPs, each RP with 10K, with 40 schedulers

**630 test client Operations**

Each scheduler will do register, list and watch for its nodes
