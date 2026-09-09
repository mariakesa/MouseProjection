“Stop trying to graduate from the thing you love. Go deeper into it.”
---------------
one trial contains multiple lick events, and the rows of licks_mat are licks, not trials.
-------------
Here, “patch” means a reward site the mouse is currently exploiting — basically one location where it can keep licking to try to obtain rewards.

So think of a trial like this:

mouse arrives at reward site
        ↓
lick → reward?
lick → reward?
lick → no reward
lick → reward?
lick → no reward
lick → no reward
        ↓
mouse decides this site is probably depleted
        ↓
leaves

I used the word patch because this task is modeled like a foraging problem. In foraging theory, a patch is a local resource location — like a berry bush, flower, or food source — that an animal exploits until it decides it is no longer worth staying.
--------------

Cluster 0	Cluster 1
licks	3.18	10.65
rewards	1.88	3.35
reward rate	0.63	0.28
failures before leaving	1.24	7.02
duration	0.38	1.58

Cluster 0 looks like a short, high-yield visit: only ~3 licks, almost 2 rewards, reward on ~63% of licks, and the mouse leaves after only ~1 failed lick.

Cluster 1 looks radically different: the mouse stays for more than three times as many licks, collects more total reward but at a much worse reward rate, and tolerates about 7 consecutive failures before leaving