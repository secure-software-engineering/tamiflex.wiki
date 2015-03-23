This page gives information on our benchmarking results from our [Technical Report (TR)](http://wiki.tamiflex.googlecode.com/hg/docs/tamiflex-tr.pdf) and from our conference submission and provides all tools to reproduce these results.

## Benchmark repository ##

We keep all raw result files and scripts in a [benchmark repository](https://github.com/secure-software-engineering/tamiflex.benchmarks/).

## Sound call graphs (Section 6.1 of TR, Section 4.1 of Conference Paper) ##

To produce dynamic call graphs, use our [JVMTI agent](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/jvmti-tracer). To produce static call graphs, use [Soot](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/soot) with [ProBe](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/probe), using the main class `probe.soot.CallGraph`. To compare both call graphs, use the main class `probe.CallGraphDiff`.

## Stability of Log Files (Section 6.2 of TR) ##

We provide all 10 iterations of [log files here](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/10-iterations). You can reproduce them using the Play-Out Agent (see [Downloads](Downloads)).

## Effect of Input Size and Code Coverage (Section 6.3 of TR, Section 4.2 of Conference Paper) ##

The computed intersections of call graphs are [available here](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/cg-comparisons) (in Probe's call-graph format). [This](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/graph-intersect-script) is the Java Program that we used to create these intersections. (An extension to Probe.)

You can see the impact of the input size on the log files by inspecting the different [log files here](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/reflection-logs). For TR: The number of phantom classes can be validated through the `soot.log` files in [this directory](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/call-graphs/avrora-default).

The log files for the interactive programs [can be found here](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/reflection-logs-interactive-programs).

## Performance overhead (Section 6.4 of TR, Section 4.3 of Conference Paper) ##

To measure the performance overhead of the agents, just run the DaCapo benchmarks with both agents.
To measure the runtime of Soot, just run Soot on the directory produced by the Plaz-Out Agent.
We provide [scripts](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/dacapo-scripts) that automate these tasks.
You can find out runtime logs in the [same place as the call-graph results](https://github.com/secure-software-engineering/tamiflex.benchmarks/tree/master/call-graphs) (the `soot.log` files).