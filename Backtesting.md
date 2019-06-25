# Market Replay (backtesting)

This page demonstrates a simple configuration to allow for using ABIDES in market replay (backtesting) mode. This uses the following agents:
- Market Replay Agent: reads the historical L3 limit order book data (orders stream) and feeds the orders into the simulation environment. Each order is characterized by the time it was placed, the direction, size, price and order type (submissions, cancellations, partial cancellations, visible and hidden executions).
- Exchange Agent: maintains the limit order book object and its' associated matching engine to allow for replicating the historical evolution of the order book.
- Experimental Agent: represents the trading strategy to be evaluated. An example is provided with the agent placing large market orders to allow for evaluating price impact.

Assuming your Python environment has the required libraries, this example can be invokes simply by executing `python abides.py -c marketreplay` on the command line, from the top-level ABIDES directory.  You may add `-v` to request verbose mode (with much behavior explanation). 

## The OrderBookOracle Class

The order book oracle is used to read and filter the historical order streams. This is initialized with the symbol to be evaluated against, the date of the historical data, number of price levels and the paths of the order streams file (message_file_path) and the order book snapshot file (orderbook_file_path). The class also contains methods for calculating various order book metrics (e.g. mid-price, spread, etc.) and methods for order book visualisations. For more information about this class, please refer to the OrderBookOracle.ipynb jupyter notebook. 

class OrderBookOracle:

    def __init__(self, symbol, date, orderbook_file_path, message_file_path, num_price_levels=10, filter_trades=False):
		self.symbol              = symbol
		self.date                = date
		self.num_price_levels    =  num_price_levels
		self.message_df          = self.readMessageFile(message_file_path)
		self.orderbook_df        = self.readOrderbookFile(orderbook_file_path)
		self.trades_df           = self.filter_trades() if filter_trades else self.message_df
		log_print("OrderBookOracle initialized for {} and date: {}".format(self.symbol, self.date))

## The Market Replay Agent

The oracle object is passed to the Kernel runner and is used by the market replay agent to submit orders into the order book. When the Kernel starts, the oracle is initialised and used by the market replay agent as the source of historical data.

	def kernelStarting(self, startTime):
		super().kernelStarting(startTime)
		self.oracle = self.kernel.oracle
		

At the first time stamp available after the market opens, the historical order book file is referenced by the market replay agent to generate a list of new limit orders necessary to replicate the opening order book. This is needed as the orders stream does not contain the orders that led to the construction of the first order book snapshot. The submitted orders are handled by the exchange agent which uses an order book implementation and matching engine to update the order book based on the submitted and matched orders. After market open, the orders stream are processed sequentially and the orders are submitted to the exchange agent as simulated time reaches the time stamp associated with each historical order. Given that the orders stream contains visible and hidden execution messages, these had to be accounted for by either cancelling or partially cancelling the corresponding resting orders in the order book.

	def wakeup (self, currentTime):
		super().wakeup(currentTime)
		self.last_trade[self.symbol] = self.oracle.getDailyOpenPrice(self.symbol, self.mkt_open)
		if not self.mkt_open or not self.mkt_close:
		  return
		order = self.oracle.trades_df.loc[self.oracle.trades_df.timestamp == currentTime]
		wake_up_time = self.oracle.trades_df.loc[self.oracle.trades_df.timestamp > currentTime].iloc[0].timestamp
		if currentTime == self.oracle.orderbook_df.iloc[0].name:
		  self.placeMktOpenOrders(order, t=currentTime)
		elif (currentTime > self.mkt_open) and (currentTime < self.mkt_close):
		  try:
			self.placeOrder(currentTime, order)
		  except Exception as e:
			log_print(e)
		self.setWakeup(wake_up_time)
	
At the end of the simulation, all the agents actions and interactions are saved in a log dataframe. An order book dataframe is also saved to show the state of the order book at different timestamps. For more information about this, please refer to the MarketReplayAgentAnalysis.ipynb jupyter notebook.
	
## The Experimental Agent

The experimental agent is configured to participate in the simulation in a manner similar to the market replay agent, with the orders submitted dependant on the experiment or trading strategy to be evaluated. The current setup of the experimental agent allows for submitting one limit or market order at a specific time with a specific quantity and price. This was designed to allow for studying price impact of market and limit orders in historical settings.

	ExperimentalAgent( id      = 2,
					   name    = "Experimental_Agent",
					   symbol  = 'AAPL,
					   startingCash = 1000000,
					   execution_timestamp = pd.Timestamp("2012-06-21 09:30:02"),
					   quantity = 1000,
					   is_buy_order = True,
					   limit_price = 500,
					   random_state = random_state )
		
    def wakeup(self, currentTime):
        super().wakeup(currentTime)
        self.last_trade[self.symbol] = 0
        if not self.mkt_open or not self.mkt_close:
            return
        elif (currentTime > self.mkt_open) and (currentTime < self.mkt_close):
            if currentTime == self.execution_timestamp:
                self.placeLimitOrder(self.symbol, self.quantity, self.is_buy_order, self.limit_price, dollar=False)
				
## The Market Replay Config File

Please refer to `config/marketreplay.py` for end-to-end flow of the simulation lifecycle
