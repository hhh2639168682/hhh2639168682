# Hi, I'm Chris

**Digital IC Design Engineer · Engineering Doctoral Student**  
数字 IC 前端设计工程师 · 工程博士在读

I work on RTL design, FPGA development and intelligent engineering workflows. My research interests include wafer-scale interconnection networks and topology-aware computing.

我关注数字芯片设计、FPGA 工程实践与智能研发工具，也在探索晶圆级互连网络和拓扑中心计算。

---

### What I work on · 研究与实践

- **Digital IC** — RTL design, interconnection systems and verification
- **FPGA** — implementation, timing closure and engineering automation
- **AI for Engineering** — multi-agent workflows and evidence-based decisions
- **Research** — wafer-scale networks and topology-aware computing

### Featured projects · 开源项目

#### [FPGA Agent Flow ↗](https://github.com/hhh2639168682/orca-auto-fpga-flow)

An open-source multi-agent engineering framework for general FPGA development — covering feature bring-up, bug fixes, timing closure and resource optimization. It combines independent worker roles, role-scoped Git worktrees, simulation evidence and deterministic SQLite acceptance gates (`sim` / `synth` / `route`).

面向通用 FPGA 研发的多智能体工程框架，覆盖功能开发、缺陷修复、时序收敛与资源优化。结合独立角色、按角色隔离的 Git 工作树、仿真证据和确定性 SQLite 验收门禁（支持 `sim` / `synth` / `route` 工作流与可插拔验收策略），让研发过程可追溯、防篡改、可恢复。

The repository includes workflow templates (`sim`, `synth` signoff, `route` timing & utilization), plus a runnable 64-bit priority encoder example with Icarus Verilog simulation and optional Vivado Tcl scripts.

`Verilog` · `SystemVerilog` · `Python` · `Git` · `Vivado` · `AI Agents`

#### [UVM Wave Debug ↗](https://github.com/hhh2639168682/uvm-wave-debug)

A waveform-driven UVM failure localization and fix-loop Agent Skill powered by [Tencent/wave-mcp](https://github.com/Tencent/wave-mcp). It pairs FST/VCD/FSDB waveforms and SystemVerilog netlists with simulation logs and RTL source to trace root causes, supporting both lightweight localization and full archived fix workflows with dual human confirmation gates and module-level simulation signoff.

面向 UVM 仿真失败定位与修复闭环的波形驱动 Agent Skill，结合腾讯蓬莱实验室开源的 [Tencent/wave-mcp](https://github.com/Tencent/wave-mcp)，以 FST/VCD/FSDB 波形与 RTL 网表作为主证据联动仿真日志与源码追查首因，支持轻量定位与完整归档双模式，并在端到端修复中强制执行定位确认门、方案确认门与模块级仿真验证。

`UVM` · `SystemVerilog` · `Waveform Debug` · `MCP` · `AI Agents`

---

**Tools & languages**  
SystemVerilog · Verilog · Python · Git · Vivado · VCS · Verdi · SpyGlass
