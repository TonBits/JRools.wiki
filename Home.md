#Welcome to the JRools wiki!

#What is JRools

A simple Java Rules Engine that can run a certain set of Actions for a given set of context data if the rule Condition is satisfied. Rules can be configured through spring application context configuration (xml). Rules can be hierarchical where the child rules will only be applied if the parent rule condition(s) are satisfied. 

This is not an application that implements a full rules engine that can be deployed and use directly but is designed as a rules engine library that can be integrated with 

#How Stuff Works

* Implement a Condition class that determines if an Action will be performed.
* Implement an Action class that performs the desired operations on the context data.
* Configure the Rule with the Condition and Action into the spring configuration.
* Obtain the RulesEngineEngine implementation (through spring injection) and call the applyRules.
