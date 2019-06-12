# Sum Service

This page demonstrates a simple configuration for multiple clients requesting that a service agent aggregate their data.  It is intended to serve as a starting framework for client-server encryption-based services.

## The Sum Client Agent

The `SumClientAgent` class defines an ABIDES agent derived from the base `Agent` class.  This agent participates in a population of similar agents who utilize a central service to perform some collective computation.  For our simple example, each sum client would like to send the service two numbers.  Once the service has a pair of numbers from all clients, it will send each of them the sum of all client numbers.  The clients will not know any other individual client's numbers.  These requests are repeated throughout a simulated day.

    class SumClientAgent(Agent):

      def __init__(self, id, name, type, random_state=None):
        # Base class init.
        super().__init__(id, name, type, random_state)

We do not require any special initialization for the sum client.  Since we want exactly the base Agent class init, we could have omitted `SumClientAgent.__init__` entirely, but it is included for illustration and in case we want to add code here later.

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

The sum client expects to be awakened via `wakeup` only one time, near simulation start.  It allows the base `Agent` to perform its wakeup activities, then places a single sum request with the previously-identified `SumServiceAgent`, transmitting two random integers between 0 and 99.  It does this via the base `Agent.sendMessage` method, passing a recipient agent ID and an instance of the `Message` class.  The body of the message is simply a Python dictionary that may contain anything.  It is up to the recipient to usefully interpret this message.

