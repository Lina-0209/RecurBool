# RecurBool: Boolean Circuit Compilation Toward Photonic Recurrent Computing

**English** · [简体中文](README.zh-CN.md)

RecurBool compiles a trained gated recurrent unit (GRU) into a fixed circuit of two-input Boolean gates. The circuit reads a character, updates its own encoded state and produces the next character scores. The same wiring runs at every time step.

This repository contains the method description and editable diagrams. The compiler, checkpoints and evaluation scripts are outside this public release.

## From a frozen GRU to a circuit

![Training data calibrates the quantizer. The compiler translates the quantized GRU into a fixed Boolean circuit that feeds its state back at the next step.](docs/figures/recurbool-conversion-pipeline.svg)

[Open the pipeline diagram](docs/figures/recurbool-conversion-pipeline.svg)

1. **Calibrate the quantizer.** Training data determines fixed scales and per-dimension codebooks for states and candidates. Error compensation reduces the effect of rounding. Weights, biases, states, gates, candidates and output scores use five-bit codes.
2. **Compile the arithmetic.** The compiler translates multiply–accumulate operations, comparisons, nonlinear maps, rounding and saturation into two-input gates. It resolves finite maps into gates and wires at compile time.
3. **Feed the state back.** The next step receives the current character and the previous state code. Inference proceeds without a floating-point teacher.

## Inside one time step

![The reset and update gates control the candidate and state mixture. The output branch encodes scores relative to their maximum.](docs/figures/recurbool-five-bit-network.svg)

[Open the recurrent network diagram](docs/figures/recurbool-five-bit-network.svg)

The reset gate acts after the recurrent affine transformation. The update gate controls how much of the old state passes through and how much of the candidate enters the new state. The readout computes each character’s score relative to the highest score. Decoding and softmax run outside the circuit.

In the diagram, $c_t$ identifies the input character, $k_t$ encodes the state, and $q_t$ encodes the output scores. The arithmetic uses the representative values of the codes. Five bits select one of 32 levels, whose numerical meaning depends on the codebook or scale.

| Quantity | W5S5-I8 representation |
| --- | --- |
| Weights, biases, states, gate values, candidates and outputs | 5-bit codes |
| Input projections, products, tree sums, recurrent and readout mappings, score differences | Up to 8 bits per value |
| Carry, guard, sticky and overflow signals | Single bits |
| Scales, codebooks and output levels | Separate metadata |

The five-bit encoding describes the values. Total storage also includes scales and codebooks.

## Validation

| Validation set | Metric | FP32 GRU | RecurBool |
| --- | --- | ---: | ---: |
| text8 | Bits per character | 1.7116 | 1.7436 |
| WikiText-2 | Bits per byte | 1.8903 | 1.9165 |

On the random inputs and long sequence prefixes tested, circuit outputs matched the finite-precision reference bit for bit. The comparison with FP32 above measures the effect of reduced precision. Mapping the circuit to photonic hardware remains a research direction.
