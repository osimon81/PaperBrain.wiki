### The Loop MicroNetwork

We can achieve the same goals with the Loop MicroNetwork. Here, we initialize our (much smaller) network of neurons involved in the loop. Assess how each neuron connects with one another using these two vectors, or using the paired data frame:

```{r}
srcLOOP <- c("Al (In)",
             "(1l)+", "(2l)+", "(3l)+", "(4l)+",
             "(3l)+")

targetLOOP <- c("(1l)+",
                "(2l)+", "(3l)+", "(4l)+", "(1l)+",
                "Bl (Out)")

loopNetwork <- data.frame(srcLOOP, targetLOOP)

head(loopNetwork)
```

Here, we plot the loop MicroNetwork. Inspecting the network, the network appears to be a positive feedback loop, where an incoming excitatory sensory neuron triggers this loop. Every time neurons fire from 1 -> 2 -> 3 -> 4 -> 1, an output neuron Bl (Out) is fired.

```{r}
micronetLoop <- function() {
  simpleNetwork(loopNetwork, fontSize = 14, nodeColour = "green",
                linkDistance = 100, zoom = FALSE)
}

micronetLoop() # generate our network!
```


### A Loop Variation

The code below constructs a data frame with two extra connections added to both srcLOOPv1 and targetLOOPv1. These extra connections can be seen at the bottom 2 rows of the outputted data frame.

Try to use the nomenclature system to figure out how this modifies the Loop MicroNetwork

```{r}
srcLOOPv1 <- c("Al (In)",
             "(1l)+", "(2l)+", "(3l)+", "(4l)+",
             "(3l)+", "(2l)+", "(5l)-")

targetLOOPv1 <- c("(1l)+",
                "(2l)+", "(3l)+", "(4l)+", "(1l)+",
                "Bl (Out)", "(5l)-", "(4l)+")

# construct data frame with source and target vectors

loopNetworkv1 <- data.frame(srcLOOPv1, targetLOOPv1)

loopNetworkv1 # display our data frame!
```

Notice the two extra rows of connections added in this variation of the Loop MicroNetwork, and how this changes the structure (and therefore functionality) of the overall Loop:

```{r}
micronetLoopv1 <- function() {
  simpleNetwork(loopNetworkv1, fontSize = 14, nodeColour = "violet",
                linkDistance = 100, zoom = FALSE)
}

micronetLoopv1() # generate our network!
```

Inhibitory interneuron 5 was formed to bridge excitatory neurons 2 and 4 in the loop, which allows the loop to run for exactly one time before terminating the loop. This variation takes synchronization of latency into account (i.e. the excitatory signal from 2 -> 3 -> 4 will reach interneuron 4 at the same time 2 -> 5 -> 4 reaches this interneuron because the same number of neurons are fired and the same number of synapses are crossed).

This MicroNetwork could be seen in a setup with sensory neuron which fires only once, and requires the signal to be terminated once this signal is directed to the output of the loop. Without the inhibitory element of interneuron 5, the loop would operate indefinitely. Signifying this structure in code, it could be represented as:

`for (i in 1:1) {`
  `triggerOutput()`
`}`

Clearly, many variations can be made using this underlying structure, and exploring factors such as signal latency (which was utilized to generate loop v1) gives this model a degree of flexibility and adaptability for predicting and modeling various neural systems in the brain using basic structures.