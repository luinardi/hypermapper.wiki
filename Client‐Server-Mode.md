In the default operating mode of HyperMapper (and many other frameworks alike) the black-box function is called by the optimizer, i.e., the optimizer initiates the optimization. This is what is described in the HyperMapper [Quick Start Guide](https://github.com/luinardi/hypermapper/wiki/Quick-Start-Guide). However, in some real-world applications, a more natural interaction between the optimizer and the black-box function is the opposite, i.e., the black-box function calls the optimizer whenever needed. In HyperMapper we dub this operating mode Client-Server mode.  

**Client-Server mode is the mode that allows a black-box function (usually a software) to call HyperMapper on demand**. The two parties communicate via a client (the third-party software) and server (HyperMapper) protocol defined by HyperMapper. The general idea of the protocol is that the client asks the server the configurations to run. So, there is the first design of experiments phase where samples are drawn and a second phase that is about the (Bayesian) optimization. When the client has enough samples the Pareto can be computed.

To enable the Client-Server mode add this line to the json file: 
```bash
“hypermapper_mode”: {
       “mode”: “client-server”
   }
```
These examples use the Client-Server mode: 
* [Client-Server Branin](https://github.com/luinardi/hypermapper/wiki/Client%E2%80%90Server-Branin)
* [Client-Server Chakong Haimes](https://github.com/luinardi/hypermapper/wiki/Client%E2%80%90Server-Chakong%E2%80%90Haimes)
* [Spatial programming language](https://github.com/luinardi/hypermapper/wiki/The-Spatial-Use-Case) (real-world application)


### Client-server protocol

The client and server communicate following a csv-like protocol via the standard output. Before calling HyperMapper, the client must create a [json configuration file](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File) and implement the communication interface between HyperMapper and the black-box function. E.g. see the Branin [configuration file](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/client-server_branin/client-server_branin_scenario.json) and [communication interface](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/client-server_branin/client-server_branin.py).

The client then calls HyperMapper to start the optimization process. When called by the client, HyperMapper will reply by requesting a number of function evaluations. Using the [Branin function](https://github.com/luinardi/hypermapper/wiki/Client%E2%80%90Server-Branin) as an example, HyperMapper will reply with:

```bash
Request 3
x1,x2
9,0
9,2
5,1
```
Note that HyperMapper starts the protocol by stating how many evaluations it is requesting, followed by the input parameters (x1 and x2 for the Branin) and a series of parameter values.

Upon receiving this message, the client must compute the function values at the requested points and reply with the input parameters and the function values:

```
x1,x2,Value
9,0,5.8,2.0
9,2,1.2,3.0
5,1,12.7,4.0
```
This protocol continues for the number of iterations specified by the client in the configuration file:
```
Request 1
x1,x2
3,1
x1,x2,Value
3,1,5.3
Request 1
x1,x2
4,1
x1,x2,Value
4,1,3.0
...
```
After all iterations are done, HyperMapper will save all explored points to a csv file and end its execution. The client can then compute the optima (or the Pareto for multi-objective problems).

### Other modes
* [Exhaustive](https://github.com/luinardi/hypermapper/wiki/Exhaustive-Mode);



