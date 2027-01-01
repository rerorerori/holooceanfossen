# holooceanfossen

The Python client of [HoloOcean](https://github.com/byu-holoocean/HoloOcean) 2.3.0 with small changes for the torpedo vehicle and the acoustic beacon, made for
[MultiAgentConsensus](https://github.com/rerorerori/MultiAgentConsensus). This is not the official HoloOcean; please use the original for
anything else. The simulator itself (Unreal Engine worlds) is not included.

## What was changed

37 of the 40 Python files are those of the 2.3.0 package. These differ:

| File | Change |
|---|---|
| `fossen_dynamics/fossen_interface.py` | `update()` accepts `dr_state`, the state estimated by a navigation filter. The autopilot then steers by the estimate, while the motion of the vehicle is still computed from the true state. Without it nothing changes. |
| `fossen_dynamics/torpedo.py` | The heading setpoint no longer makes the vehicle turn the long way round at ±180°. The integral terms of the depth, pitch and heading controllers are limited. A roll controller was added. |
| `sensors.py` | `AcousticBeaconSensor`: data that arrive without a message type are ignored instead of stopping the program with "Invalid Acoustic MSG type". An unknown type still raises the error and is now named in it. |

**Why `dr_state`:** a simulated autopilot normally sees the exact position. A real vehicle only knows its own estimate, so navigation errors
should also affect where it steers.

## Using it

1. Install HoloOcean 2.3.0 and its Ocean package as described in the [HoloOcean documentation](https://byu-holoocean.github.io/holoocean-docs/).
2. Find the installed package: `python -c "import holoocean; print(holoocean.__path__[0])"`
3. Keep copies of the three files in the table above, then replace them with the files from here.

```python
acceleration = fossen.update("auv0", state, dr_state=estimated_state)   # 19 values, laid out like DynamicsSensor
```

The changes were used only with the torpedo vehicle and depth and heading control, in simulation.

## Credits and license

HoloOcean is made by the BYU FROST Lab; the vehicle models come from Thor I. Fossen's
[PythonVehicleSimulator](https://github.com/cybergalactic/PythonVehicleSimulator). Both are under the MIT License, see [LICENSE](LICENSE).
If you use this in research, cite the HoloOcean papers.
