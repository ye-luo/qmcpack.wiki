The following output stream prints on rank 0 only:
```
app_log() # std::cout 
app_warning() # std::cerr << "WARNING "
app_error() # std::cerr << "ERROR "
```
Use them when the printed message is identical on all the MPI ranks.
If not, print with std::cout or std::cerr unless printing on rank 0 only is desired.
Avoid directly using app_error() because usually the program needs to be properly stopped and the message must be printed properly.

To stop the exectution:
1) abort(), exit() **DO NOT USE**
2) APP_ABORT(msg). noMPI case calls exit(1), MPI case calls MPI_Abort(MPI_COMM_WORLD). **Deprecated way**.
3) throw std::runtime_error(msg). When an unhandled exception is caught, catch internally calls APP_ABORT(msg). If multiple ranks hit APP_ABORT approximately at the same time, multiple copies of the message may gets printed.
4) Communicate::barrier_and_abort(msg). All ranks in the communicator should call this function to avoid hanging. Internally `if (!rank()) std::cerr << msg` ensures printing only once. Suitable for errors replicated on every node. 

In noMPI case, difference is subtle among all exit methods.

In MPI case, the situation is more complicated.
* If the calling class has a communicator and the error is triggered on every rank. method 4 is best.
* If the calling class has no communicator object, method 3 is preferred.
Avoid APP_ABORT(msg) which adds difficulty to unit tests.

The following pattern in the current code is sick.
```
app_error() << "    Global grid needs to be defined." << std::endl;
APP_ABORT("ECPComponentBuilder::buildSemiLocalAndLocal");
```
A non-root rank may abort all the ranks before rank 0 hitting the error printing.
 
Currently 2), 3) and 4) add "Fatal Error. Aborting at " before msg.