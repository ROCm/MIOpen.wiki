Please look at
* https://github.com/ROCmSoftwarePlatform/MIOpen/pull/868#issuecomment-823529901
* https://github.com/ROCmSoftwarePlatform/MIOpen/pull/868#issuecomment-823567676

## How to run the trial branch on several nodes in parallel

* Use the `rocmtest-trial` label for the one of the nodes. Use `rocmtest-trial-N` (where N is 2, 3, 4 and so on) for other nodes. Assign unique N for each node.
* Run the trial branch. The job will begin testing the first node.
* Open the page of this job at Jenkins Web UI (begin from micimaster.amd.com/job/MLLibs/job/MIOpen). At that page, use the `[Replay]` button to run the job again. Before launching the job, change change `rocmtest-trial` to `rocmtest-trial-2` in the Jenkinsfile. It will test the node labeled with `rocmtest-trial-2`.

![](https://user-images.githubusercontent.com/12697412/133515107-cfb6765e-88a5-4930-8581-b35a831d2f79.png)
* Repeat previous step until all nodes are covered with jobs.


