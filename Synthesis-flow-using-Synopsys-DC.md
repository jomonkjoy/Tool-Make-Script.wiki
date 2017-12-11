Welcome to the Tool-Make-Script wiki!
# Synthesis FLOW
1. Develop HDL (Verilog/SystemVerilog/VHDL)
2. Specify Library
`link_lib`
`target_lib`
`symbol_lib`
`synthesis_lib`
`create_mw_lib`
3. Read Design
`analyze`
`elaborate`
`read_file`
4. Determine Design Environment
`set_operating_condition`
`set_drive_strength`
`set_driving_cell`
`set_fanout_load`
`set_min_library`
`set_wire_load_model`
5. Set design Constraints
* Design rule constraints
`set_max_transistors`
`set_max_fanout`
`set_max_capacitor`
* Design optimization constraints
`create_clock`
`set_clock_latency`
`set_propagation_clock`
`set_clock_uncertainty`
`set_clock_transition`
`set_input_delay`
`set_output_delay`
`set_max_area`
6. Set compiler strategy
`top down`
`bottom up`
7. Synthesis & optimize the design
`compile_ultra`
`compile`
8. Analyse & resolve design problems
`check_design`
`create_qor_snapshot`
`query_qor_snapshot`
`report_area`
`report_constraints`
`report_timing`
9. Save the design database
`write_file`
