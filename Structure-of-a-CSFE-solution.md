A CSFE solution is deployed as a directory tree with the following structure:

```
/solution_name
  /service1_name
  /service2_name
  ...
```

The services used within the solution's data flow description each reside in their own sub-directories off the solution root directory. Usually the service directories are siblings in this tree, but you can nest them, if you like, to form groups.

Where the service directories are in the tree or how they are named is of no concern to the CSFE - as long as they all can be found by the CSFE's service crawler under the one root directory.

At runtime the CSFE will create more directories. Each service will get its own `/input` and `/output` directory. Also the flow itself will get an `/input` and `/output` directory. The resulting structure looks like this:

```
/solution_name
  /input
  /output
  /service1_name
    /input
    /output
  ...
```

The CSFE executes the data flow by moving data files through those directories and calling the services to process them.

You can pour input files for the data flow into the root `/input` directory, and at the end you can pick up any results in the root `/output` directory.

Please note: Do not rely on input or output files of the flow or any service having specific names. If you need to identify certain data you need to look inside the files.