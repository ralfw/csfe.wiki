A CSFE data flow connects operations on data files to form a multi-stage processing pipeline. Operations are implemented by services which are small console applications.

In its simplest form a data flow consists of just one operation, e.g.

`split`

The operation name `split` refers to some service the CSFE has found with the same name. When running this flow the CSFE will hand any input file to the operation, run the service behind it, and pick up any output file(s) and move them on. In this case output files of the service are also output files of the flow, since there are no more operations downstream after `split`.

To compose a flow from several operations connect them with the _flow operator_ `>`. It's supposed to show how data flows from left to right through the operations.

`split > normalize > count`

Now the output of `split` becomes the input of `normalize` and only the output of `count` is the output of the flow.

String together any number of operations like this. The CSFE will take care of moving the data through this pipeline.

### Passing arguments
If you want to use the same service in different contexts it is useful to be able to parameterise it. You can do so by passing an argument to the operation:

`checkFor("42")`

The argument may be a single string in brackets. It will replace the placeholder `%argument` in the service definition's arguments.

## 2-dimensional flows
Data flow solutions to more difficult problems not just require a larger number of operations but might not be possible at all with only 1-dimensional data flow, i.e. data flows with only one branch.

For example, what if input data comes in two different kinds which require different ways of processing? The first operation of a data flow then maybe would need to classify the data first and then processing would take different paths through the flow:

```
/--(input)--> classify
                |  |
                |  + --(a)--> S --(b)--> T --(output)---+-->\
                |                                       |
                +--(x)--> U ------(output)--------------+
               
```

Input of kind _a_ in this case would flow through a two-step process, input of kind _x_, though, would only be processed by a single operation.

This can be expressed with a _switch_ in a data flow description:

`classify > (A: S > T, X: U)`

A _switch_ operation consists of several flows separated by `,` within `(...)` brackets.

Each flow is started with a tag (`A:` and `X:` in this example). The CSFE uses the tag to decide which flow to let process the data coming from the preceding operation. For that purpose the _switch_ looks at the output files of `classify` and checks if their filenames end with `A` or `X` like `01234-A` or `abcde-X`.

If an operation has several outputs then it needs to tag its output files all going into the same service local `/output` directory. A _switch_ operation immediately following such an operation then will route the files depending on the tag.

At the end of the _switch_, however, output from all paths will be united into a single input for the next operation, e.g.

`classify > (A: S > T, X: U) > W`

This is even true if no explicit downstream operation is present. Then the output from _switch_ will become the output of the flow.