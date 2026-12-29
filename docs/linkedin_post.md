# LinkedIn post — Task 4 (multiple images, single post, light theme, extra professional)

Attach in order: 01_timing_diagram_light.png, 02_registered_timing_light.png,
03_results_summary_light.png, 04_final_summary_light.png

---

Task 4 of my VLSI Design Internship at @SWYNEX Technologies: Document Timing and Results ✅

This final task brings the complete design journey together — from specification (Task 1) and Verilog implementation (Task 2) to simulation-based verification (Task 3), and now a structured documentation of timing behaviour and overall results.

Design under review: y = (~reset) & enable & input_a & input_b, where reset is active-high and dominant, and enable acts as an active-high control gate.

Timing analysis documented:
• Combinational core — no clock involved; the output responds directly to input changes, with reset asserting dominance immediately at any point in time
• Registered wrapper — rising-edge clocked operation introducing exactly one cycle of latency, a key consideration for pipeline budgeting
• Asynchronous reset behaviour — the registered output clears immediately upon reset assertion, without waiting for a clock edge, and remains dominant over subsequent clock activity
• Practical considerations — transient/glitch behaviour in combinational paths and why a registered output is preferred for clean synchronous sampling

Results summary:
• 16/16 truth-table combinations verified — 100% functional coverage
• 5/5 directed corner cases passed, including reset dominance and enable-off conditions
• 2/2 registered timing checks passed, confirming latency and asynchronous reset
• Overall: PASS — all 23 simulation checks successful

Documenting timing and results with clear assumptions and limitations — including the scope boundary that no synthesis, setup/hold characterisation, or timing closure was performed — is an essential part of professional digital design practice, ensuring that verification claims are precise, reproducible, and honest about what was and was not proven.

Grateful to @SWYNEX Technologies for this structured, hands-on VLSI internship experience.

Full project: https://github.com/wahid17-tech/SWYNEX-Document-timing-and-results

#SWYNEX #Internship #VLSI #DigitalDesign #Verilog #Simulation #Verification #TimingAnalysis
