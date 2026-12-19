# Awesome MHS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Anthropic's Model Hardware Standard for connecting AI models to hardware.

This list curates technical implementations: specs, SDKs, drivers, harnesses, wrappers, and protocol tooling.

FastMHS is an independent directory and wrapper effort, not affiliated with Anthropic.

## Contents

- [Official](#official)
- [Directories & Discovery](#directories--discovery)
- [Packages & Wrappers](#packages--wrappers)
- [Unofficial / Inspired-by](#unofficial--inspired-by)
- [Related Ecosystems](#related-ecosystems)

## Official

- [Anthropic Model Hardware Standard](https://www.modelhardwarestandard.com/) - Apply-only as of August 2026. No public GitHub organization repositories yet (github.com/modelhardwarestandard exists with 0 public repos).

## Directories & Discovery

- [FastMHS Directory](https://gofastmhs.com/) - Independent partner/catalog directory for MHS-compatible devices and services.

## Packages & Wrappers

- [FastMHS](https://github.com/carllippert/fastmhs#readme) - Python name-holder package (`pip install fastmhs`). Wraps devices and will expose MHS+MCP+CLI when released. Updates at gofastmhs.com. **Note: Not a released SDK yet.**
- [quilt-mhs](https://github.com/SuperInstance/quilt-mhs#readme) - Community/unofficial inspired-by work. **Not affiliated with or endorsed by Anthropic.**

## Unofficial / Inspired-by

Projects exploring MHS concepts independently. **Not affiliated with or endorsed by Anthropic.**

- [tongriyaotxt/open-mhs](https://github.com/tongriyaotxt/open-mhs#readme) - Community exploration of MHS concepts.
- [SCUT-ESA/open-mhs](https://github.com/SCUT-ESA/open-mhs#readme) - Independent MHS-inspired implementation.
- [Open-MHS](https://github.com/Abenor-Labs/Open-MHS#readme) - Unofficial vendor-neutral driver spec positioned as an open alternative to Anthropic MHS.
- [mhs-demo](https://github.com/sidman76/mhs-demo#readme) - Demo agent for an MHS-style read/write pattern against simulated lab hardware over MCP.
- [topsun-bot/model-hardware-standard](https://github.com/topsun-bot/model-hardware-standard#readme) - Notes/tracking write-up on Anthropic Model Hardware Standard (AI agents ↔ physical devices). Explicitly not the official spec. **Not affiliated with or endorsed by Anthropic.**
- [OpenMHS](https://github.com/Pratyush-exe/OpenMHS#readme) - Unofficial shared spec sketch for language models to discover and operate hardware.
- [mhs-ics-skills](https://github.com/Ashigo-Research/mhs-ics-skills#readme) - Open Claude agent skills for ICS/OT (ladder logic, Modbus, OPC UA); MHS integration described as in progress.
- [hardmesh](https://github.com/huzjie/hardmesh#readme) - Unofficial MHS-inspired AI hardware control mesh / lab automation platform (device abstraction, multi-protocol drivers, calibration, safety guardrails, LLM agent control). Apache-2.0. **Not affiliated with or endorsed by Anthropic.**
- [vraj130/open-mhs](https://github.com/vraj130/open-mhs#readme) - Open-source reconstruction of MHS concepts: manifest-described hardware devices, read/write/invoke primitives, safety limits, and MCP integration. Includes simulated and physical hardware (Pico 2 thermostat). **Not affiliated with or endorsed by Anthropic.**
- [A3S-Lab/MHS](https://github.com/A3S-Lab/MHS#readme) - Deterministic virtual hardware laboratory for testing A3S agents at the MHS boundary. Conveyor workcell simulation with safety interlocks, fault injection, and MCP integration. **Not affiliated with or endorsed by Anthropic.**
- [edge-mhs](https://github.com/fastly/edge-mhs#readme) - Fastly Compute edge security gateway for MHS-over-MCP (safety limits, quotas, audit). **Not affiliated with or endorsed by Anthropic.**
- [MHS Bambu Lab printer](https://github.com/zhenwei2972/Model-hardware-standard-Bambu-labs-#readme) - Community MCP server for Bambu Lab A1/P1/X1 printers over LAN with MHS-shaped read/write channels, device descriptors, and driver-enforced safety limits. **Not affiliated with or endorsed by Anthropic.**
- [mhsbench](https://github.com/bluitz/mhsbench#readme) - Driver-enforced safety boundary and human-checkpoint run loop for AI-operated lab instruments (sim). Modeled on Anthropic MHS. **Not affiliated with or endorsed by Anthropic.**
- [EVA-Client](https://github.com/Noietch/EVA-CLIENT#readme) - Real-robot deployment, evaluation, and data-collection framework; its EVA-MHS preview (branch dev/mcp_preview) explores an MHS-style agent-to-hardware interface via an MCP service that lets coding agents inspect runtime state, call policy models, and control robots. Apache-2.0. **Not affiliated with or endorsed by Anthropic.**
- [Qwen-MM-Plugins MHS](https://github.com/QwenLM/Qwen-MM-Plugins#readme) - MHS capability (src/capabilities/mhs, Apache-2.0) in QwenLM's multimodal agent plugins: Model Hardware Standard adapters exposed as MCP tools (mhs_discover, mhs_meta_info, mhs_read, mhs_write, mhs_health_check, mhs_reset) with host-side safety limits, emergency stop, and a bundled mock adapter. **Not affiliated with or endorsed by Anthropic.**
- [TARE](https://github.com/MrBesterTester/TARE#readme) - Trusted Adapter for Readback-verified Equipment: independent MHS-inspired design (MIT) that lets AI agents operate lab instruments through discover/configure/measure/operate, confirming every command by instrument readback and qualifying measurements with calibration/uncertainty/age, with checks running outside the model; ships a stdio MCP server, a Python package (mhs2), and four simulated instruments (microscope, oscilloscope, robot arm, liquid handler + plate reader). **Not affiliated with or endorsed by Anthropic.**
- [MHS Interop Bridge](https://github.com/bahtoo/mhs-interop-bridge#readme) - Open-protocol drivers, physical-world evals and cookbooks for MHS (MIT): a SiLA 2 driver that generates an MHS manifest from an instrument's Feature Definition, file-drop and ASTM/HL7 clinical-analyzer drivers, reusable interlocks, and 23 fault-injection safety/capability scenarios with an independent invariant checker; uses a small mhs_shim stand-in until the real SDK is public, simulated instruments only. **Not affiliated with or endorsed by Anthropic.**
- [KNambiarDJsc/Open-MHS](https://github.com/KNambiarDJsc/Open-MHS#readme) - Independent model-agnostic supervisory gateway between agents and programmable hardware: draft spec v0.1 + JSON Schemas, deterministic policy, readback-verified command engine, hash-chained audit log, MCP server and Python SDK (Rust; simulated devices only, pre-alpha). **Not affiliated with or endorsed by Anthropic.**
- [Agnes MHS](https://github.com/AgnesAI-Labs/agnes-harness/tree/main/packages/mhs#readme) - Independent same-name "Model Hardware Standard" device protocol inside Agnes Harness (Apache-2.0): devices dial AgnesHub, register tools and data sources, and take calls/stream data; ships an MHS 1.0 spec plus MOS (Model Observation Standard), a JSON Schema, an mhs-check conformance suite, Python/TypeScript device libraries and sample devices that run without hardware. Its README says it is independent of Anthropic's standard of the same name. **Not affiliated with or endorsed by Anthropic.**
- [MHS-Pi-Gateway](https://github.com/1005John/mhs-pi-gateway#readme) - Unofficial Chinese-language Raspberry Pi device gateway by 1005John (MIT), billed as an early "shadow" implementation aligned to the Model Hardware Standard's public ideas (its spec notes the official MHS spec is not public yet): YAML device capability descriptors, MCP control for cloud agents, an offline local rule engine, a seven-stage safety guard chain with risk tiers, a JSONL audit log, and ESP32-S3 reference firmware. **Not affiliated with or endorsed by Anthropic.**
- [OpenHAL](https://github.com/sohan-bhat/OpenHAL#readme) - Unofficial open-source protocol for AI agents to control hardware (Python, Apache-2.0, v0.1 in development): one `.hal.yaml` device file format with person-confirmed limits, a safety kernel (range/rate/interlock/confirmation checks, single-use grants, global stop, hash-chained audit log), MCP setup for Claude Desktop/Claude Code/Cursor, and ~34 simulator-tested drivers (SCPI, Klipper, LeRobot, PyLabRobot, SiLA 2, ROS 2, etc.). README says it is not affiliated with Anthropic or MHS and maps its concepts to publicly described MHS in spec/MHS-MAPPING.md, planning an adapter once a spec is public. **Not affiliated with or endorsed by Anthropic.**
- [Vision–Tactile Assembly Assistant](https://github.com/bell-312/vision-tactile-robot-assembly-assistant#readme) - Unofficial robot assembly assistant by bell-312 (Apache-2.0, MuJoCo/Franka Panda simulation) that combines RGB coarse positioning, six-axis force feedback and contact-aware skills (probing, plane alignment, spiral search, compliant insertion) in an observe–decide–act–verify agent loop; built on Agnes Harness, registering the simulated robot as an Agnes MHS device via AgnesHub with camera/wrench sources via Agnes's Model Observation Standard (Agnes MHS is independent of Anthropic's standard of the same name). **Not affiliated with or endorsed by Anthropic.**
- [tianma-afk/OpenMHS](https://github.com/tianma-afk/OpenMHS#readme) - Early WIP MCP-based hardware control platform (Python package model-hardware-standard v0.1.0 with FastAPI, PyVISA/PyVISA-py; no license file) so agents can read and operate hardware devices; Chinese README documents transport-agnostic Endpoint discovery with TCP and VISA transports for lab instruments (PyVISA-py resource enumeration plus VXI-11 scan of private subnets; no device identification or registration yet) and ships an .mcp.json. **Not affiliated with or endorsed by Anthropic.**
- [HomeGuard](https://github.com/aslan2008aslan/HomeGuard#readme) - Autonomous inspection framework for home service robots (Apache-2.0): LLM brain + Agnes Harness runtime + Agnes same-name MHS device protocol (agnes_mhs, AgnesHub call validation) driving a Hiwonder TurboPi; camera reads return images into model context. **Not affiliated with or endorsed by Anthropic.**
- [raise-sim-app](https://github.com/tzk1212123/raise-sim-app#readme) - RAISE surfactant contact-angle lab simulator and planner benchmark (LLM vs Bayesian optimisation) with an MHS-style device layer for an OT-2/camera/analyser rig, MCP server and web dashboard (simulated; no conformance claim). **Not affiliated with or endorsed by Anthropic.**
- [PKU-YuanGroup/OpenMHS](https://github.com/PKU-YuanGroup/OpenMHS#readme) - Open draft agent-to-equipment contract (0.9 first public preview, MIT code / CC BY 4.0 spec) from Peking University's Yuan group (OpenAI4S): endpoint-enforced safety (limits, interlocks, permits, latching e-stop), per-action receipts chained into an offline-verifiable evidence log, declared simulators with fidelity contracts, JSON-RPC over stdio/HTTP plus MCP projection, CLI and stdlib-only Python SDK, JSON Schemas, self-issued conformance suite, driver packages and a ~2,967-repo lab-automation/robotics registry. README says inspired by Anthropic's MHS research preview; appendix D says it is not a reimplementation or compatible dialect. **Not affiliated with or endorsed by Anthropic.**
- [Arunmadhavan28/mhs](https://github.com/Arunmadhavan28/mhs#readme) - Unofficial native Windows/Linux desktop app (pywebview) branded "MHS — Model Hardware System" (no license file): non-technical users type a plain-language goal; it plans hardware actions (locally or via NVIDIA NIM / OpenRouter / BYOK), safety-checks (deny-list, allow-list, human-approval gate, LAYA zero-token routing/safety), executes on mock / desktop mouse-keyboard / Raspberry Pi-Jetson GPIO backends, and traces actions. Personal, non-commercial use. Does not implement Anthropic's official spec. **Not affiliated with or endorsed by Anthropic.**
- [mhs-spike](https://github.com/romilly/mhs-spike#readme) - Unofficial workstation-side Python spike by romilly (MIT, v0.1.0) for experiments with MHS and Arm's open-source Device Connect. The first experiment lets Claude Code read the state of lazydoro, a Raspberry Pi pomodoro timer, over the Device Connect MCP bridge (D2D Zenoh; meta-tools `describe_fleet`, `list_devices`, `get_device_functions`, `invoke_device`; read RPCs `get_state`, `get_settings`, `get_distance`). **Not affiliated with or endorsed by Anthropic or Arm.**

## Related Ecosystems

Adjacent projects with MHS interest or compatibility efforts:

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot#readme) - Robotics framework that has announced MHS interest. No MHS implementation merged as of late August 2026.
- [Strands Labs robots](https://github.com/strands-labs/robots#readme) - Public robot drivers. MHS support was preview-gated; full in-repo implementation status pending verification.
- [URML](https://github.com/URML-MARS/URML#readme) - Open language for robot intent (Apache-2.0): spec, reference runtimes, validator, LLM bridge, and conformance suite. MHS-adjacent; integration notes, no claimed compatibility.

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.
