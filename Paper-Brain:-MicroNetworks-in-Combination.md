## Combining MicroNetworks

### Isolated MicroNetworks

As mentioned, every neuron which is part of a distinct MicroNetwork has a unique identifier. As a result, multiple networks can be stitched together and viewed as a singular, poly-network assembly. In the following code, we put the "And" and "Loop" networks in the same environment (not neurally connected, however). This is in order to allow you to manipulate both MicroNetworks and visualize the multiplicity of ways that they can be connected to one another.

```{r}
micronetAndLoop <- function() {
  srcBOTH <- c(srcAND, srcLOOP)
  targetBOTH <- c(targetAND, targetLOOP)
  
  dualComponentNetwork <- data.frame(srcBOTH, targetBOTH)
  
  simpleNetwork(dualComponentNetwork, fontSize = 14, nodeColour = rainbow(6),
                linkDistance = 100, zoom = TRUE)
}

micronetAndLoop()
```

### Combined MicroNetworks

Manipulating the two networks, they can easily be seen as discrete entities — however, we can also combine these two networks to form a larger, more complex network.

For instance, if we wanted to develop a network model where if A, B, and C were all true, a positive feedback loop would be the output, we can develop the micronetwork here:

```{r}

# The only change made here is adding "Da (Out)" to the end of our src list.

srcAND <- c("Aa (In)", "Ba (In)", "Ca (In)",
            "(1a)+", "(2a)+", "(3a)+",
            "(1a)+", "(2a)+", "(3a)+",
            "(4a)+", "(4a)+", "(6a)-",
            "(7a)-", "(5a)+", "Da (Out)")

# The only change made is adding "Al (In)" to the end of our target list.

targetAND <- c("(1a)+", "(2a)+", "(3a)+",
               "(4a)+", "(4a)+", "(4a)+",
               "(5a)+", "(5a)+", "(5a)+",
               "(6a)-", "(7a)-", "(5a)+",
               "(5a)+", "Da (Out)", "Al (In)")

# The following vectors of neurons were not modified at all.

srcLOOP <- c("Al (In)",
             "(1l)+", "(2l)+", "(3l)+", "(4l)+",
             "(3l)+")

targetLOOP <- c("(1l)+",
                "(2l)+", "(3l)+", "(4l)+", "(1l)+",
                "Bl (Out)")

micronetAndLoop()
```

In a case like this, it's as easy as linking the output neuron Da (Out) to the input neuron Al (In), and assembling the rest of the network using the `micronetAndLoop()` function we wrote earlier.

While this neural network appears more complicated, the function reflects exactly what structure we designed for it. In other words, if input neurons Aa (In), Ba (In), and Ca (In) all experience a stimulus, they will result in output neuron Bl (Out) releasing regular pulses due to the positive feedback loop.

We can link up MicroNetworks in many different configurations to model any variety of neuronal pathway, provided that we have a basic understanding of the structural motifs which represent these computational operators in our target organisms.