# Sum Service

This page demonstrates a simple configuration for multiple clients requesting that a service agent aggregate their data.  It is intended to serve as a starting framework for client-server encryption-based services.

## The Sum Client Agent

The `SumClientAgent` class defines an ABIDES agent derived from the base `Agent` class.  This agent participates in a population of similar agents who utilize a central service to perform some collective computation.  For our simple example, each sum client would like to send the service two numbers.  Once the service has a pair of numbers from all clients, it will send each of them the sum of all client numbers.  The clients will not know any other individual client's numbers.  These requests are repeated throughout a simulated day.

    class SumClientAgent(Agent):

      def __init__(self, id, name, type, random_state=None):
        # Base class init.
        super().__init__(id, name, type, random_state)

We do not require any special initialization for the sum client.  Since we want exactly the base Agent class init, we could have omitted `SumClientAgent.__init__` entirely, but it is included for illustration and in case we want to add code here later.

`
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
`

There are four main simulation lifecycle messages available for agents to hook into the beginning and end of the simulation if they need to.  These are `kernelInitializing`, `kernelStarting`, `kernelStopping`, and `kernelTerminating`.  You may see the ABIDES paper for more detail, but in general, first `kernelInitializing` is called for all agents and then `kernelStarting` is called for all agents before the first tick of simulation, and first `kernelStopping` is called for all agents and then `kernelTerminating` is called for all agents after the last tick of simulation.

The sum client requires only `kernelStarting`.  It uses this opportunity to ask the kernel for the agentID of a `SumServiceAgent`, and remembers this as an agent from whom it can request sum services.  Note that the sum client _is not_ given a reference to the other agent, only a numeric identifier.  This ensures it cannot bypass the Kernel when sending messages, and it cannot directly invoke methods of the other agent.  At the end of `kernelStarting`, the agent requests an initial wakeup call at a random time within the first five seconds of the simulation -- just to ensure the clients are not all working in chronological lockstep.
