#Welcome to the JRools wiki!

#What is JRools

A simple Java Rules Engine that can run a certain set of Actions for a given set of context data if the rule Condition is satisfied. Rules can be configured through spring application context configuration (xml). Rules can be hierarchical where the child rules will only be applied if the parent rule condition are satisfied. 

#How Stuff Works

1 Implement a Condition class that determines if an Action will be performed.
2 Implement an Action class that performs the desired operations for the context data.
3 Configure the Rule with the Condition and Action into the spring configuration.
4 Obtain the RulesEngineEngine implementation (through spring injection) and call the applyRules