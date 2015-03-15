This page gives information on our benchmarking results from our [Technical Report (TR)](http://wiki.tamiflex.googlecode.com/hg/docs/tamiflex-tr.pdf) and from our conference submission and provides all tools to reproduce these results.

## Benchmark repository ##

We keep all raw result files and scripts in a [benchmark repository](http://code.google.com/p/tamiflex/source/checkout?repo=benchmarks).

## Sound call graphs (Section 6.1 of TR, Section 4.1 of Conference Paper) ##

To produce dynamic call graphs, use our [JVMTI agent](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/jvmti-tracer). To produce static call graphs, use [Soot](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/soot) with [ProBe](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/probe), using the main class `probe.soot.CallGraph`. To compare both call graphs, use the main class `probe.CallGraphDiff`.

## Stability of Log Files (Section 6.2 of TR) ##

We provide all 10 iterations of [log files here](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/10-iterations). You can reproduce them using the Play-Out Agent (see [Downloads](Downloads.md)).

## Effect of Input Size and Code Coverage (Section 6.3 of TR, Section 4.2 of Conference Paper) ##

The computed intersections of call graphs are [available here](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/cg-comparisons) (in Probe's call-graph format). [This](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/graph-intersect-script) is the Java Program that we used to create these intersections. (An extension to Probe.)

You can see the impact of the input size on the log files by inspecting the different [log files here](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/reflection-logs). For TR: The number of phantom classes can be validated through the `soot.log` files in [this directory](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/call-graphs/avrora-default).

The log files for the interactive programs [can be found here](http://code.google.com/p/tamiflex/source/browse/?repo=benchmarks#hg/reflection-logs-interactive-programs).

## Performance overhead (Section 6.4 of TR, Section 4.3 of Conference Paper) ##

To measure the performance overhead of the agents, just run the DaCapo benchmarks with both agents.
To measure the runtime of Soot, just run Soot on the directory produced by the Plaz-Out Agent.
We provide [scripts](http://code.google.com/p/tamiflex/source/browse/#hg/dacapo-scripts) that automate these tasks.
You can find out runtime logs in the [same place as the call-graph results](http://code.google.com/p/tamiflex/source/browse?repo=benchmarks#hg/call-graphs) (the `soot.log` files).