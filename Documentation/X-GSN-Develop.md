# Writing new wrappers
All standard wrappers are subclasses of gsn.wrapper.AbstractWrapper. Subclasses must implement the following four (4) methods:

1. boolean initialize()
2. void finalize()
3. String getWrapperName()
4. DataField[] getOutputFormat()

Each wrapper is a thread in the GSN. If you want to do some kind of processing in a fixed time interval, you can override the run() method. The run method is useful for time driven wrappers in which the production of a sensor data is triggered by a timer. Optionally, you may wish to override the method 

   `boolean sendToWrapper(String action, String[] paramNames, Object[] paramValues);`

## initialize() method
This method is called after the wrapper object creation. The complete method prototype is as follows:

   `public boolean initialize();`

In this method, the wrapper should try to initialize its connection to the actual data producing/receiving device(s) (e.g., wireless sensor networks or cameras). The wrapper should return true if it can successfully initialize the connection, false otherwise. GSN provides access to the wrapper parameters through the following method call:

   `getActiveAddressBean().getPredicateValue("parameter-name");` 

For example, if you have the following fragment in the virtual sensor configuration file:
`<source >
<address wrapper="x">
<predicate key="range">100</predicate>
<predicate key="log">0</predicate>
</address>`

You can access the initialization parameter named range with the following code:

    if(getActiveAddressBean().getPredicateValue("range") != null)
    {...}