## The Neuron Model

The graphs you'll see in the Images subfolder in this repository are a digital iteration of a project I started in mid-2021, called "Paper Brain." I set up basic neuron models on paper which consist of only two actions (or activities): 

- A neuron will fire an excitatory pulse when triggered
- A neuron will fire an inhibitory pulse when triggered

Pulses (action potentials) are additive — so, if a neuron A receives 2 inhibitory pulses and 3 excitatory pulses from presynaptic neurons, neuron A will fire. If the same neuron receives 3 excitatory pulses and 3 inhibitory pulses, neuron A will not fire.

Furthermore, with this model, all neuronal connections are assumed to be unidirectional — between a presynaptic neuron and a postsynaptic neuron, a pulse will only ever propagate from presynaptic to postsynaptic neuron.

Evidently, this is an oversimplification for neuronal activity (no clear exploration of how networks change over time, variations in neurotransmitters, or neuromodulation). However, it can be a pretty nifty tool to learn how to explore the grey areas between what we call "neural networks" in a computational perspective, and a biological one.

## Decision-making

To begin, I started by exploring how we make decisions. In the context of code, we can rely on certain structures to give our programs functionality. In effect, the code we use, when we use `if`, `ifelse`, or `else` statements, gives our programs autonomous "decision-making" capacity (if only in any basic sense).

### Fight OR Flight

The stress response — the triggered release of stress hormones to respond to a potentially threatened environment — can be triggered by both external and internal changes in an environment or cognition, respectively. However, for simplicity, let's consider some environmental factors that might contribute to such a response:

- Sensory: Feeling a sense of pain in response to an environmental change
- Visual: Sighting a predator or dangerous object in one's immediate vision
- Auditory: Hearing a sound associated with a particular conditioned fear

These are all factors that could contribute to the release of stress hormones, in any combination. Either a sensory, visual, or auditory stimulus could result in this response (or even all three at the same time).

In code, we could use OR (| operator), AND (& operator), or even NOT (! operator) to assess these sensory inputs. My model does not account for what we'd refer to as "weights" in an artificial neural network sense (yet), which considers how important a sensory input is in determining the overall result following the circuit. However, using the previously-mentioned model for neurons, we can actually model what these functions may look like in a biological sense.

### Motive

When we put together the structures for decision-making operators, these may be the structural motifs we may want to search for when we consider the expanse of the neural circuits in the human brain.

While this depiction may not currently be completely generalizable to a brain in its complexity, analyzing the simplest model may present us with an easier model we can use to dissect the true circuits.