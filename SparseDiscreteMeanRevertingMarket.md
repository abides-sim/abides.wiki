# Sparse Discrete Mean Reverting Market Example

This document briefly outlines how to configure a basic sparse discrete mean reverting financial market with one exchange and a collection of "zero intelligence" background agents.

By _sparse discrete_ we refer to a simulation process whereby events can occur at any nanosecond during the day, but arbitrary amounts of time can also be skipped with zero computation cost.  This is possible due to the use of event-based rather than stepwise time advancement, and the use of a continuous mean reverting fundamental process which can be evaluated at any time without the necessity of evaluating all prior time "steps" (as in the discrete case).

This permits simulation of "realistic" market time scales where the timing of individual trades is precise, and high frequency trading is possible, but the simulation still proceeds quickly in the usual case of less frequent actions per trader (seconds or minutes).

Assuming your Python environment has the required libraries, this example can be invokes simply by executing `python abides.py -c sparse_zi` on the command line, from the top-level ABIDES directory.  You may add `-v` to request verbose mode (with much behavior explanation) or specify a particular random seed with `-s 100` (using any number) for reproducible behavior.

More information on configuring your environment and obtaining the required libraries will be added soon.

## The Exchange Agent

The `ExchangeAgent` class defines an ABIDES agent derived from the base `Agent` class by way of the `FinancialAgent` class.  This agent acts as a typical stock exchange with limited hours, a continuous double auction mechanism, multiple trading symbols each with a limit order book, and a core set of actionable messages and responses dealing with orders and administration.  For our baseline example, the exchange will support a modest population of traders producing a "background" market into which a strategy could be injected.

Here we briefly discuss the important parameters and methods of the `ExchangeAgent` class.

    class ExchangeAgent(FinancialAgent):

      def __init__(self, id, name, type, mkt_open, mkt_close, symbols, book_freq='S',
                   pipeline_delay = 40000, computation_delay = 1, stream_history = 0,
                   log_orders = False, random_state = None):

Each exchange requires an opening (`mkt_open`) and closing time (`mkt_close`) as pandas.Timestamp objects.  Prior to the opening time, the market will respond to limited queries, such as requests to know the opening time.  After the closing time, the market will respond to limited queries, such as the last trade price for an equity.  Order-related requests will not be honored outside these operating hours.

Each exchange also requires a dictionary `symbols` of symbols which can be traded on the exchange.  Each trading symbol is a dictionary key.  The value for each symbol is another dictionary holding important parameters for the symbol (for example, hyper parameters used to control the random generation of the fundamental value series for the symbol).

The `book_freq` parameter controls if and how the exchange will archive snapshots of the order book at the end of the simulation.  A parameter value of None disables archival of the order book.  Any other value is passed to Pandas as a Timestamp frequency to which the order book should be resampled (e.g. `1S` for one second, `5T` for five minutes, etc).

The `pipeline_delay` parameter adds a parallel processing pipeline delay (in integer nanoseconds) to order-related orders on the exchange.  Order actions are applied immediately, but any outbound messages to agents are delayed by this duration.  The exchange is _not_ delayed for this duration.  It can still accept and process new messages during the pipeline delay.

The `computation_delay` parameter functions as for any Agent.  It delays the agent from processing new messages for the specified integer nanosecond delay after returning from message handling.  Outbound messages also receive the delay.  This simulates the agent being "busy" for the specified time, and outbound messages being generated after the processing is complete.

The `stream_history` parameter specifies an integer length of executed trades for the exchange to remember per symbol.  It will also store all order activity leading up to those trades.  This is useful for certain types of order-book aware agents like the Heuristic Belief Learning agent.

The `log_orders` parameter (boolean) controls whether the exchange will log, to its personal Agent log, all order-related activity.  Disabling this can speed the simulation when not needed.


    ### Simulation lifecycle messages.

    def kernelStarting(self, startTime):
      # self.kernel is set in Agent.kernelInitializing()

      # Find an SumServiceAgent which can answer our queries.  It is guaranteed
      # to exist by now (if there is one).
      self.serviceAgentID = self.kernel.findAgentByType(SumServiceAgent)

      log_print ("Agent {} requested agent of type Agent.SumServiceAgent.  Given Agent ID: {}",
                 self.id, self.serviceAgentID)

      # Request a wake-up call as in the base Agent (spread across five seconds).
      super().kernelStarting(startTime + pd.Timedelta(self.random_state.randint(low = 0, high = 5000000000), unit='ns'))

There are four main simulation lifecycle messages available for agents to hook into the beginning and end of the simulation if they need to.  These are `kernelInitializing`, `kernelStarting`, `kernelStopping`, and `kernelTerminating`.  You may see the ABIDES paper for more detail, but in general, first `kernelInitializing` is called for all agents and then `kernelStarting` is called for all agents before the first tick of simulation, and first `kernelStopping` is called for all agents and then `kernelTerminating` is called for all agents after the last tick of simulation.

The sum client requires only `kernelStarting`.  It uses this opportunity to ask the kernel for the agentID of a `SumServiceAgent`, and remembers this as an agent from whom it can request sum services.  Note that the sum client _is not_ given a reference to the other agent, only a numeric identifier.  This ensures it cannot bypass the Kernel when sending messages, and it cannot directly invoke methods of the other agent.

The `util.util.log_print` method is a useful one for simulation performance.  As in this example, it is good to include frequent calls to `log_print` to illustrate what an agent is doing.  `log_print` is superior to the builtin `print` because it respects ABIDES' "silent mode", avoiding even the overhead of formatting strings which will not be printed.  Builtin `print` statements should be used only for serious warnings or errors, and will always be displayed.  "Silent mode" is the ABIDES default.  Invoke ABIDES with the -v (verbose) parameter to turn off silent mode and allow `log_print` output to be displayed.

At the end of `kernelStarting`, the agent requests an initial wakeup call at a random time within the first five seconds of the simulation -- just to ensure the clients are not all working in chronological lockstep.

    ### Simulation participation messages.

    def wakeup (self, currentTime):
      # Allow the base Agent to do whatever it needs to.
      super().wakeup(currentTime)

      # This agent only needs one wakeup call at simulation start.  Afterwards,
      # it will simply request new sums when answers are delivered to previous
      # queries.

      # At that wakeup, it places its first sum query.
      n1, n2 = [self.random_state.randint(low = 0, high = 100) for i in range(2)]

      self.sendMessage(self.serviceAgentID, Message({ "msg" : "SUM_QUERY", "sender": self.id,
                                                      "n1" : n1, "n2" : n2 })) 

The first of two mandatory methods to participate in an ABIDES simulation is `wakeup`.  This method is called by the Kernel when a `WAKEUP` message reaches the front of the chronological event priority queue.  The Kernel invokes the correct agent's `wakeup` method and passes it the current simulation time.  The agent may then do anything it likes, but note that the simulation cannot proceed until ``wakeup`` returns.  Also note that no other information is passed to the agent.  It must use its own internal state to guide its behavior after being awakened.

The sum client allows the base `Agent` to perform its wakeup activities, then places a single sum request with the previously-identified `SumServiceAgent`, transmitting two random integers between 0 and 99.  It does this via the base `Agent.sendMessage` method, passing a recipient agent ID and an instance of the `Message` class.  The body of the message is simply a Python dictionary that may contain anything.  It is up to the recipient to usefully interpret this message.

    def receiveMessage (self, currentTime, msg):
      # Allow the base Agent to do whatever it needs to.
      super().receiveMessage(currentTime, msg)

      if msg.body['msg'] == "SUM_QUERY_RESPONSE":
        log_print("Agent {} received sum query response: {}", self.id, msg)

        # Now schedule a new query.
        self.setWakeup(currentTime + pd.Timedelta('1m'))

The second required method for simulation participation is `receiveMessage`.  This is called by the Kernel when a `MESSAGE` message reaches the front of the event queue, and represents a message sent from one agent to another.  The Kernel will call the recipient agent's `receiveMessage` method, passing it the current simulation time, and the message which must be an instance of the `Message` class.

The sum client allows the base `Agent` class to handle any initial processing and then adds special handling for the message type it cares about: `SUM_QUERY_RESPONSE`, which means the sum service has completed a request.  The sum client reports the received sum and then schedules a new request for approximately one minute later.


## The Sum Service Agent

The `SumServiceAgent` class defines an ABIDES agent derived from the base `Agent` class.  This agent waits to receive pairs of numbers from a population of `SumClientAgent` entities, sums all of their numbers to a single total, and reports that total to all of the clients.  At the end of the day, it displays an accumulation of all the sums calculated.

    class SumServiceAgent(Agent):

      def __init__(self, id, name, type, random_state=None, num_clients=10):
        # Base class init.
        super().__init__(id, name, type, random_state)

        # How many clients should we wait for?
        self.num_clients = num_clients

        # A list of the numbers to sum: dictionary keyed by agentID.
        self.numbers = {}

        # We track the total sum for the entire day to print at the end.
        self.total = 0

The `SumServiceAgent` requires one initialization parameter beyond the base `Agent` class: knowledge of the number of clients it should expect to service.  This is necessary in the example, because the service agent waits to report a sum until _all_ client agents have sent it a pair of numbers.  If the service agent operated on a fixed schedule instead, it would not require this parameter.  It also initializes instance variables to hold the numbers received from clients and the daily total for eventual display.

    ### Simulation lifecycle messages.
    def kernelStarting(self, startTime):
      # self.kernel is set in Agent.kernelInitializing()

      # This agent should have negligible computation delay.
      self.setComputationDelay(1000000)    # 1 ms

      # Request a wake-up call as in the base Agent.
      super().kernelStarting(startTime)

The `SumServiceAgent` defines two of the four possible simulation lifecycle methods.  During `kernelStarting`, it sets its computation delay to one millisecond, as opposed to the five seconds used by the sum clients.  This means it will be allowed to act much more often in the simulation, if necessary, as the Kernel enforces these computation delays.  Invoking the base `Agent.kernelStarting` method allows the base Agent to request a wakeup call for the simulation's first available time step, as it usually does.

    def kernelStopping(self):
      # Print the total sum for the day, only for completed sum requests.
      print("Agent {} reports total sum: {}".format(self.id, self.total))

      # Allow the base class to perform stopping activities.
      super().kernelStopping()

The second lifecycle method used is the `kernelStopping` method.  This will be called at the end of the simulation, after the last possible time step has passed.  The `SumServiceAgent` simply uses the opportunity to display the total sum of client numbers processed during the entire day.

    ### Simulation participation messages.

    # The service agent does not require wakeup calls.

As noted, the `SumServiceAgent` does not require any wakeup calls, because it is a responsive agent driven entirely by requests from other agents.  It will receive at least one wakeup call anyway, because it will request one automatically at the beginning of the simulation via the base `Agent.kernelStarting` method, but this will be handled by the base `Agent.wakeup` method.

    def receiveMessage (self, currentTime, msg):
      # Allow the base Agent to do whatever it needs to.
      super().receiveMessage(currentTime, msg)

      if msg.body['msg'] == "SUM_QUERY":
        log_print("Agent {} received sum query: {}", self.id, msg)
        self.numbers[msg.body['sender']] = (msg.body['n1'], msg.body['n2'])

      if len(self.numbers.keys()) >= self.num_clients:
        # It is time to sum the numbers.
        self.processSum()

        # Then clear the pending queries.
        self.numbers = {}

The `SumServiceAgent` does all of its work during the `receiveMessage` method, which is invoked to deliver messages from other agents.  It first allows the base `Agent` class to do any standard message handling, then invokes its special behavior if the message is of the type `SUM_QUERY`, which is the sum clients' request type.  When a `SUM_QUERY` message is received, the sum service agent simply stores it in the instance variable `self.numbers`, a dictionary with the client ID as the key, and the received numbers as a 2-tuple.  Note that this means a client can effectively replace an earlier request with a new one, if done before the sum service agent invokes its computation phase.

After all message processing is complete, the agent tests to see if it has received the expected total number of requests (one per client).  If so, it handles the computation via the `processSum` method and then clears the `numbers` instance variable for a fresh start on a new round of requests.  Note that other than the mandatory ABIDES simulation participation methods described herein, agents are just another Python class, and arbitrary methods and attributes can be used as desired.  The `processSum` method is one such, and has nothing in particular to do with the ABIDES framework.

    ### Sum client numbers and respond to each client.
    def processSum (self):

      current_sum = sum([ x[0] + x[1] for x in self.numbers.values() ])
      self.total += current_sum

      log_print("Agent {} computed sum: {}", self.id, current_sum)

      for sender in self.numbers.keys():
        self.sendMessage(sender, Message({ "msg" : "SUM_QUERY_RESPONSE", "sender": self.id,
                                           "sum" : current_sum }))

Once the sum service agent has received requests from all clients, it invokes the `processSum` method.  This method totals up all of the numbers received from the clients and transmits a message to each client (separately) with that sum.  As with the sum client, it uses the `Agent.sendMessage` method, passing it a recipient ID and an instance of the `Message` class.  The body of the message is any Python dictionary.  The agent also accumulates a "total total" to report at the end of the day.

## The Sum Configuration File

Each ABIDES experiment begins with a configuration file in the `./config` directory.  These configuration files are simply Python code that sets up and then kicks off the desired simulation environment.  There is a lot of similarity among experimental configurations.  The primary element that will change is the agent population and parameterization.

    import argparse

    parser = argparse.ArgumentParser(description='Detailed options for example sum config.')
    parser.add_argument('-c', '--config', required=True,
                        help='Name of config file to execute')
    parser.add_argument('-l', '--log_dir', default=None,
                        help='Log directory name (default: unix timestamp at program start)')
    parser.add_argument('-s', '--seed', type=int, default=None,
                        help='numpy.random.seed() for simulation')
    parser.add_argument('-v', '--verbose', action='store_true',
                        help='Maximum verbosity!')
    parser.add_argument('--config_help', action='store_true',
                        help='Print argument options for this config file')

    args, remaining_args = parser.parse_known_args()

    if args.config_help:
      parser.print_help()
      sys.exit()

ABIDES uses the standard Python `argparse` module to handle command line parameters.  The sum configuration uses only the standard ABIDES parameters.  The arguments are parsed with the `parse_known_args` method because we permits `abides.py` and the config files to 'peel off' arguments in multiple stages, leaving the rest for possible subsequent parsing.

The `-c <config name>` parameter is read by the `abides.py` bootstrapper and used to select a configuration file.  The `-l <log dir>` optional parameter can be used to force a particular name on the log subdirectory (under `./log`) where all log files will be written; if omitted, the directory name will be the current timestamp.  The `-s <seed>` optional parameter can be used to set a global random seed to kick off the experiment, producing consistent results if all underlying code depends on this seed; if omitted, the current timestamp is used to seed the experiment.  The optional `-v` parameter requests verbose mode, in which all calls to the `util.log_print` method will actually be processed; if omitted, the simulation runs in silent mode and calls to `util.log_print` are efficiently discarded.  The optional `--config_help` parameter displays help text about the parameters and exits without starting a simulation.

    historical_date = pd.to_datetime('2014-01-28')

    midnight = historical_date
    kernelStartTime = midnight

    kernelStopTime = midnight + pd.to_timedelta('17:00:00')

    defaultComputationDelay = 1000000000 * 5

This section controls the basic setup of time in the simulation.  It is required to specify a specific date to simulate, as a Pandas Timestamp object.  If no particular real world date is required (e.g. for historical market data), any arbitrary date may be given.  The sum configuration is using generated market data, not historical, so an arbitrary date is used.

For the sum configuration, the Kernel will begin simulating time at midnight on the selected date.  The call to `pd.to_datetime` has already defaulted to midnight on the given date, so this is the correct time.  The Kernel will end simulation time at 5:00 PM the same day, as computed using a 17 hour offset with `pd.to_timedelta`.  Note that these timestamps would not necessarily be the same as market open or close times, were we using an exchange agent.  This is the general method for working with times in ABIDES: Pandas Timestamp objects modified by Pandas Timedelta objects.

The final line configures the default computation delay for all agents in the simulation.  ABIDES implements the idea of "thinking time" for each agent.  This permits experiments which explicitly account for (and effectively penalize) agents that take a long time to compute their decisions.  All messages sent by the agent during a wake cycle will be delayed by the agent's computation time, and the agent will be unable to receive any new outside information (`wakeup` or `receiveMessage`) until its computation time has passed.

    kernel = Kernel("Base Kernel", random_state = np.random.RandomState(seed=np.random.randint(low=0,high=2**32)))

This line instantiates the ABIDES Kernel, which is the primary driver and gatekeeper for the simulation.  It handles message passing, enforces the passage of time, and performs other core functions.  Here we supply it with an initialized RandomState object (using the global seed) to allow reproduction of the same simulation.

    agent_count = 0
    agents = []
    agent_types = []

These lines are used to track the agent population as we instantiate various instances of the `Agent` class and its children.  `agent_count` tracks the total number of agents created, `agents` is a list of the actual initialized agent objects (to pass to the Kernel), and `agent_types` is a matching list of the exact subclass to which each agent belongs (for summarization of results by agent "type").

    num_clients = 10

    agents.extend([ SumServiceAgent(0, "Sum Service Agent 0", "SumServiceAgent",
                    random_state = np.random.RandomState(seed=np.random.randint(low=0,high=2**32)),
                    num_clients = num_clients) ])
    agent_types.extend(["SumServiceAgent"])
    agent_count += 1

Here we configure the single `SumServiceAgent` for the experiment.  This class is described above.  We pass it a unique agent ID, a unique agent name, an agent type (for reporting by type), and an initialized `RandomState` object that it should use for all stochastic operations.  Parameters beyond these are class-specific.

    a, b = agent_count, agent_count + num_clients

    agents.extend([ SumClientAgent(i, "Sum Client Agent {}".format(i), "SumClientAgent", random_state = np.random.RandomState(seed=np.random.randint(low=0,high=2**32))) for i in range(a,b) ])
    agent_types.extend([ "SumClientAgent" for i in range(a,b) ])
    agent_count += num_clients

Here we configure the population of `SumClientAgent` instances.  This class is also described above.  It takes the same basic parameters as the `SumServiceAgent`, but here a list comprehension is used to easily create many at once.

    latency = np.random.uniform(low = 21000, high = 13000000, size=(len(agent_types),len(agent_types)))

    for i, t1 in zip(range(latency.shape[0]), agent_types):
      for j, t2 in zip(range(latency.shape[1]), agent_types):
        if j > i:
          if (t1 == "SumClientAgent" and t2 == "SumClientAgent"):
            latency[i,j] = 1000000000 * 60 * 60 * 24    # Twenty-four hours.
        elif i > j:
          latency[i,j] = latency[j,i]
        else:
          latency[i,j] = 20000

This section of code configures our pairwise communication latency matrix for the agent population.  We initialize a square matrix (from agent, to agent, latency in ns) with latency values that range from "colocation" latencies to "New York City to Seattle" latencies.  The subsequent for loops override this with a special 24 hour latency for clients communicating with other clients (because this is forbidden in our experiment), a 20 microsecond delay for clients communicating with themselves via loopback, and mirrors the bottom half of the matrix to match the top half so all latency is pairwise symmetric.

    noise = [ 0.25, 0.25, 0.20, 0.15, 0.10, 0.05 ]

This section defines an extremely simple latency noise model, which can add a few nanoseconds of extra delay to message delivery.  The list index is the number of nanoseconds to add and the value is the probability of selecting that index.  Thus it represents a probability density function for latency noise.

    kernel.runner(agents = agents, startTime = kernelStartTime, stopTime = kernelStopTime,
                  agentLatency = latency, latencyNoise = noise,
                  defaultComputationDelay = defaultComputationDelay,
                  log_dir = log_dir)

Once everything is configured, we finally kick off the Kernel we earlier configured, passing it the agent population list, start and stop time for simulation, latency matrix and noise model, the default computation delay for agents, and the output log directory.  Note that agents can always update their own individual computation delay to better represent their activities.