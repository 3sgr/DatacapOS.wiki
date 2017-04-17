# 3sgrMath
Mathematical operations for everyone!
## Abstract
This library is designed to provide rich support for complex computations and logical operations.
## Structure
It consists of several independent modules:
### Custom Actions
This module has consists of two parts:
* Code required by Datacap to comply with Custom Action format.At the moment the only entry point function available for execution in rules is <b>ProcessFormula(\<formula\>)</b>, where \<formula\> is an expression that is very similar to Algebraic equation in a form of <b> A = B + C </b> with a few exceptions.
* Implementation of all "Datacap-specific" delegates. Formula may contain specific keywords that can be also incorporated in the formula. Consider the following formula: <b>@B.TotalPages=Count("//B/D/P")</b> Read more [here](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-supported-mathematical-operations#keywords)
### Formula Processor
This module is an abstract formula processor. It parses the right side of equation (that might be just a single function) in attempt to resolve it to a single value. This value will always be returned as String (due to the nature of software), but can be one of the [data types](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-supported-mathematical-operations#supported-data-types) currently supported.
### Functions
This module consists of delegate functions that are combined into a dictionary (where key is a unique string identifier) that is passed to the [Formula Processor](https://github.com/3sgr/DatacapOS/wiki/3sgrMath#formula-processor). All of the functions declared (and implemented) here are irrelevant to Datacap objects or data. Consider the following: If [Formula Processor](https://github.com/3sgr/DatacapOS/wiki/3sgrMath#formula-processor) encounters a keyword (aka function call) it will refer to the list of functions passed along to the [Formula Processor](https://github.com/3sgr/DatacapOS/wiki/3sgrMath#formula-processor) from the Functions module <b> and </b> Custom Actions module to search for the implementation of that particular function, unless parameter is the lowest level (either a value or a reference - aka smart parameter). If the parameter is another functions (e.g. sin(cos(1))) [Formula Processor](https://github.com/3sgr/DatacapOS/wiki/3sgrMath#formula-processor) will work on computing the inner value first.
### Samples
Please follow this [link](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-Samples) for samples.