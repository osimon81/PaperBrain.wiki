# Limitations

## Modular Simplicity

(may not account for brain complexity)

## Coloring Limitations

Use of the `simpleNetwork()` function allows for flexible creation of force-directed representations of biological neural networks. However, some limitations in the function narrow the scope of how these models can be made easier to understand. While `interpretNeuron()` can be run on every neuron to determine the activity of each neuron, setting up a color scheme for labeling distinct colors for excitatory, inhibitory, input or output neurons.

Counteracting this limitation may be achieved by using the `forceNetwork()` function, which grants more customization options for force-directed networks, including colors, and is a future direction encouraged for this project.

## Transmission Directionality

Examining the network as simply a force-directed network in isolation, without reference to the list of source and associated target neurons, can make it unintuitive to establish the directionality of the signal (from input neurons to interneurons to output neurons).

Since connections between a source (presynaptic) neuron and a target (postsynaptic) neuron are assumed to be unidirectional, potentially changing the ambiguous lines represented in typical force-directed networks to unidirectional arrows may clarify the ambiguity.

## Modular Generalizability

Recent advances in the field of [_in vivo_ calcium imaging](https://www.inscopix.com/miniature-microscope-technology) have allowed for the opportunity to inspect synapses at the microscale, and by extension, neural circuits. Inspection of circuits and firing patterns for an array of model organisms can inform how to update the structures of previously-established MicroNetworks to anatomically-correct representations.

Cross-matching the connectivity of these modules across various regions in an organism, accessed through minimicroscopes may allow updated pathways to be generalizable across an entire brain for that organism.



# Future Directions

One of the primary aims of the PaperBrain / MicroNetwork project is to allow for a simple interface where researchers in Systems or Computational Neuroscience and various other fields can construct these models using language one might ordinarily see while programming. For instance, a programmer could write:

`if (A & B & C) {`
  `while (I == FALSE) {`
    `triggerOutput()`
  `}`
`}`

PapeRBrain could interpret this code as a combination of an And MicroNetwork (recognizing the `&` operator) and a Loop MicroNetwork (recognizing the `while` loop), and construct the neurobiological representation of this code using `networkd3`.

(Looking carefully at this code, the Loop MicroNetwork may be constructed as a Loop unit with some input neuron I acting as an inhibitory element on the positive feedback loop)

Constructing these complex assemblies can be modular, and MicroNetwork units such as "And," "Loop," "Not," and "Or" (among others) can be modularly assembled using the syntax of computer programming (which may be a useful construction interface for programmers).

Another goal of the PBMN project is to inspect the basic modular circuits which form the nervous systems of simpler organisms, and design a directory for MicroNetworks where the relevant units for certain species can be easily retrieved. As a sub-goal, I would like to standardize the nomenclature for neurons in MicroNetworks, to minimize confusion.

Finally, I hope to make the visualizations more functional by designing an interface where the circuit can be interacted with: various neurons can be triggered in order to assess the circuit's redundancies, areas for improvement, or simply effectiveness.
