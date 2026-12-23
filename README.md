# generative-art

Generative art and interactive visualizations built with HTML5 Canvas, WebGL and JavaScript.

## [Open the gallery](https://madmartigan1.github.io/generative-art/)

| Piece | What it is |
|---|---|
| [Shapes of Spacetime](https://madmartigan1.github.io/generative-art/spacetime.html) | Six spacetimes from general relativity, plus a tesseract and a Klein bottle. Turn them, morph between them and change the numbers behind them. |
| [Curved-Space Circuit](https://madmartigan1.github.io/generative-art/hyperbolic-circuit.html) | A simulated electrical circuit wired so that its signals travel through negatively curved space. Tap a node to send a pulse. |
| [Black Hole in a Circuit](https://madmartigan1.github.io/generative-art/circuit-black-hole.html) | A simulated transmission line with a moving zone that signals cannot outrun. Send ripples from either side of the horizon and see which ones escape. |
| [Particle Collider](https://madmartigan1.github.io/generative-art/particle-collider.html) | Smash protons together inside a simplified detector, follow the pieces, and hunt for the Higgs boson in the pile of results. |
| [Quantum Observer Effect](https://madmartigan1.github.io/generative-art/quantum-eye.html) | Photons travel as waves until the eye sees them. |
| [Hot Dog Enlightenment](https://madmartigan1.github.io/generative-art/hot_dog.html) | Ten hot dogs, eight buns, and inner peace. |

## How it was built

Each piece is a single HTML file with no libraries and nothing to install. Download one, open it in a browser, and it runs.

*Shapes of Spacetime*, *Curved-Space Circuit*, *Black Hole in a Circuit* and *Particle Collider* grew out of memories of plotting surfaces in MATLAB and simulating circuits in PSpice at university. All four were written with [Claude Code](https://claude.com/claude-code), and all four can show you code to run yourself:

- **Shapes of Spacetime** gives a short MATLAB script for every shape, using your current slider values.
- **Curved-Space Circuit** exports the circuit on screen as a PSpice netlist and as a MATLAB script.
- **Black Hole in a Circuit** does the same, starting from the last ripple you sent.
- **Particle Collider** exports the collision on screen as a MATLAB script, and the amplifier that reads out a silicon sensor as a PSpice netlist.

### How the code was checked

| Checked with | What was compared | Result |
|---|---|---|
| [GNU Octave](https://octave.org/) 11.3 | All eight shape scripts, against the page's own 3D coordinates | Same shapes, to within rounding |
| [GNU Octave](https://octave.org/) 11.3 | Five exported curved-space circuits, voltage at every node | Within 1% of the peak voltage |
| [ngspice](https://ngspice.sourceforge.io/) 47 | The same five curved-space circuits | Within 0.4% of the peak voltage |
| [GNU Octave](https://octave.org/) 11.3 and [ngspice](https://ngspice.sourceforge.io/) 47 | Five exported black hole circuits, voltage at every joint | Both within 0.1% of the peak voltage |
| [GNU Octave](https://octave.org/) 11.3 | Six exported collisions | Same masses, and every track within 2 millimetres |
| [ngspice](https://ngspice.sourceforge.io/) 47 | The amplifier pulse from the same six collisions | Within 0.1% of the peak voltage |

Octave runs MATLAB-style code and ngspice runs SPICE netlists. Both are free and open source. The exports have not yet been run in MATLAB or PSpice themselves.

## Credits and further reading

- **The curved-space circuit:** P. M. Lenggenhager and others, *Simulating hyperbolic space on a circuit board*, Nature Communications 13, 4373 (2022). [Free on arXiv](https://arxiv.org/abs/2109.01148), [journal version](https://www.nature.com/articles/s41467-022-32042-4). The authors built a real 85-node board. The version here swaps the roles of the capacitors and inductors, so pulses travel like ordinary waves.
- **The black hole circuit:** P. D. Nation, M. P. Blencowe, A. J. Rimberg and E. Buks, *Analogue Hawking Radiation in a dc-SQUID Array Transmission Line*, Physical Review Letters 103, 087004 (2009). [Free on arXiv](https://arxiv.org/abs/0904.2589). They proposed a superconducting line with a moving slow zone. The version here uses ordinary inductors and capacitors. It shows the trapping and stretching of waves, but not the quantum glow.
- **The ideas behind it:**
  - S. W. Hawking, *Black hole explosions?*, [Nature 248, 30 (1974)](https://doi.org/10.1038/248030a0), on why black holes should glow.
  - W. G. Unruh, *Experimental Black-Hole Evaporation?*, [Physical Review Letters 46, 1351 (1981)](https://doi.org/10.1103/PhysRevLett.46.1351), which extended the idea to sound in a moving fluid.
  - R. Schützhold and W. G. Unruh, *Hawking Radiation in an Electromagnetic Waveguide?*, Physical Review Letters 95, 031301 (2005). [Free on arXiv](https://arxiv.org/abs/quant-ph/0408145). It brought the idea to electrical waveguides.
- **The collider:**
  - CMS Collaboration, *Observation of a new boson at a mass of 125 GeV with the CMS experiment at the LHC*, Physics Letters B 716, 30 (2012). [Free on arXiv](https://arxiv.org/abs/1207.7235).
  - ATLAS Collaboration, *Observation of a new particle in the search for the Standard Model Higgs boson with the ATLAS detector at the LHC*, Physics Letters B 716, 1 (2012). [Free on arXiv](https://arxiv.org/abs/1207.7214).
  - CMS Collaboration, *Particle-flow reconstruction and global event description with the CMS detector*, JINST 12, P10003 (2017). [Free on arXiv](https://arxiv.org/abs/1706.04965). The source for the detector's layers, magnet and tracker size.
  - CMS Collaboration, *Commissioning and Performance of the CMS Silicon Strip Tracker with Cosmic Ray Muons*, JINST 5, T03008 (2010). [Free on arXiv](https://arxiv.org/abs/0911.4996).
  - Z and Higgs boson masses from the [Particle Data Group](https://pdg.lbl.gov/).
  - The detector here is simplified, and Higgs bosons appear far more often than in real life.
- **The spacetimes:** the choice of six geometries was inspired by the poster *6 Geometries of Spacetime* by Philosophy of Physics. The shapes, code and captions here are original.
- **The physics:** the spacetimes are named for Hermann Minkowski, Karl Schwarzschild, Roy Kerr, Willem de Sitter, and Friedmann, Lemaître, Robertson and Walker, all building on Albert Einstein's general relativity.

MATLAB is a trademark of The MathWorks, Inc. PSpice is a trademark of Cadence Design Systems, Inc. This project is not affiliated with either.
