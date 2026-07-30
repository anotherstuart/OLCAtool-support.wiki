This page explains the functions of the nodes within the OLCA causal framework.

## Links 

### Creating Links between nodes 
Links allow nodes to influence each other. <br>

Hover over the outer edge of a node until the cursor becomes a plus icon (+) and the edge of the node highlights in red. 

Left Click and drag a link to any part of another node to create a connection.<br>

* If you have already made a link between two nodes an error message will read “Edge Inavlid: This edge already exists!”<br>

* You cannot make the nodes link in cyclical chain of causal influence. If you try to make a link that creates a cyclical chain an error message will read "Edge Invalid: Adding this edge would create a cycle!"<br>


## Inputting State Likelihoods

You can set state likelihoods by hovering over the settings icon in the bottom middle of any node. Left click when the cursor becomes a pointer finger.<br>

For a node with no links feeding into it, you can clearly see and set the likelihoods of each state through the table format. The states display in the top row of the table and you can change the name of any state at any time by left clicking with your cursor. The state likelihoods are displayed in the row below.  <br>
By default, a node has 2 states, but you can add as many states as required. **However, having too many states can make the model more complicated and difficult to manage**.<br>

To set the initial likelihoods of a node click on the likelihood value for each state in the table under the State heading,.
* Enter the likelihood as a decimal number, if you do not do this an error message will read "Value must be a number"
* The likelihoods for all states add up to exactly 1, if you do not do this an error message read "Each row must sum to 1."<br>

When a node has other nodes feeding into it, its states appear as part of the relevant scenarios. 
In this case, you need to enter the likelihood of each state being reached in the context of the other node's states. You input these likelihoods as decimals within the table format.<br>



## Playing with node functions in the network 

### Pause

Click pause icon to the left of the screen

This freezes all automatic calculations and visual updates for the states.
This is useful when you want to change multiple numbers or settings without the visuals constantly updating in real time.<br>

While Pause is enabled, you can make changes without triggering recalculations. Once you press Play again, the automatic calculations resume and all visuals update based on your changes.

### View icon 

Click eye icon 

Allows you to see the appearance of the network when no states have been marked as achieved (100%). This may be useful when ….

### Scenario Testing

After entering probabilities, you can experiment with different scenarios.

For example:
* See how one node affects the rest of the system.
* Mark a state as fully active or completed to simulate a 100% occurrence.



