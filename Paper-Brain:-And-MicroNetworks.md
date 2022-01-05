# Paper Brain

## On paper

The paper representations of the structures that will be generated below can be found in my [PaperBrain repository on GitHub](https://github.com/osimon81/PaperBrain), under the *Images* folder. Feel free to excuse the scribbles :)

## On the screen

### Loading `networkd3`

We'll start by loading `networkD3`, once this package is installed. We'll use the `simpleNetwork()` function to plot our functional motifs for conditional operators:

```{r}
library(networkD3)
library(readr)
```


### The And MicroNetwork

The structure of the `simpleNetwork()` function is designed to generate a [force-directed network](https://en.wikipedia.org/wiki/Force-directed_graph_drawing). The syntax is based on a vector of sources (the nodes or neurons which project out to other neurons), and targets (the nodes or neurons which the sources project to). In the `simpleNetwork()` function, the indices for a certain source and target are paired, such that in the generated diagram, a connection exists between the source neuron and the target neuron.

In the code below, two character vectors are added to the global environment in order to generate a force-directed diagram. The nomenclature for each neuron in the vectors is as follows:

- Neurons with a + or - at the end of their name will either generate an excitatory or inhibitory impulse once they are triggered. For instance, (1a)+ is excitatory, and (6a)- is inhibitory.
- Neurons with a capital letter (A, B, or C) outside of parentheses are either input neurons or output neurons. Neuron Aa (In) is an input neuron, and neuron Da (Out) is an output neuron. Assume all input and output neurons are excitatory.
- The lowercase letter in front of the capital letter (for In/Out neurons) or numbers (for +/- interneurons) are unique letter identifiers corresponding to which motif these neurons are a part of. In this case, all of these neurons are labeled with an "a," which indicate that these are all part of the AND MicroNetwork.

In the context of this syntax, we can understand that input neuron Aa (In), located in the srcAND vector, is connected to excitatory interneuron (1a)+, located in the targetAND vector.

The nomenclature system may appear overly complicated at a glance, but this system ensures that every neuron in a MicroNetwork (or combination of MicroNetworks) can be isolated and identified. I'm also open to suggestions as to how the nomenclature for these neuron models can be improved, so feel free to reach out!

While visualization of this network solely based on these two vectors can be relatively complex, we can use this information to plot our visualization using `simpleNetwork()`.

```{r, echo = TRUE}
srcAND <- c("Aa (In)", "Ba (In)", "Ca (In)",
            "(1a)+", "(2a)+", "(3a)+",
            "(1a)+", "(2a)+", "(3a)+",
            "(4a)+", "(4a)+", "(6a)-",
            "(7a)-", "(5a)+")
targetAND <- c("(1a)+", "(2a)+", "(3a)+",
               "(4a)+", "(4a)+", "(4a)+",
               "(5a)+", "(5a)+", "(5a)+",
               "(6a)-", "(7a)-", "(5a)+",
               "(5a)+", "Da (Out)")

andNetwork <- data.frame(srcAND, targetAND)

head(andNetwork)

```

Using `head(andNetwork)` shows the first 6 rows of the data frame we constructed, where we pair the source and target vectors. This is a better way to inspect connectivity, and this is the data we will feed into the `simpleNetwork()` function.


The function below plots our And MicroNetwork. The graph is interactive, and nodes can be dragged around to better visualize the network. You can mouse-hover over neurons to reveal the neurons they're connected to. I recommend dragging the input neurons to one side and outputs to the other side, in order to see the connections between neurons better.

```{r}
micronetAND <- function() {
  simpleNetwork(andNetwork, fontSize = 14,
                linkDistance = 100, zoom = FALSE)
}


micronetAND()
```
