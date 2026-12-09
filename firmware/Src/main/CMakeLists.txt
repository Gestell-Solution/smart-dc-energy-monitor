idf_component_register(
    SRCS "main.c"
    INCLUDE_DIRS "."
    REQUIRES config
             hal_power_sensor hal_display hal_alert_io hal_storage hal_net hal_clock
             srv_connectivity srv_persist
             app_measure app_energy app_alarm app_ui app_mqtt_api
)
