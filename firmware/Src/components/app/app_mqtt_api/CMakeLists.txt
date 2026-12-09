# MQTT messages and commands
# Add SRCS here when source files are written.
idf_component_register(
    INCLUDE_DIRS "include"
    REQUIRES app_measure app_energy app_alarm srv_connectivity
)
